# Setup — Building the Compliant Caido Rig

Everything here is verified against Caido 0.60.x + caido-mcp-server v4. Adjust paths for your OS; commands shown for Linux.

## 0. Prerequisites

- **Caido desktop app installed and running.** The app multiplexes its GraphQL API AND its interception proxy on one listener, default `127.0.0.1:8080`. There is no separate "proxy port" to configure — if a user is confused by proxy settings, this is why.
- **Go toolchain 1.25+** (builds from source — preferred over piping install scripts from the internet).
- The researcher's **platform alias** (Intigriti: find your `@intigriti.me` forwarding alias in your platform profile; verify it forwards by sending yourself a test mail before registering accounts).

## 1. Install the CLI + MCP server

```bash
go install github.com/c0tton-fluff/caido-mcp-server/v4/cmd/caido-mcp-server@latest
go install github.com/c0tton-fluff/caido-mcp-server/v4/cmd/caido-cli@latest
export PATH="$PATH:$(go env GOPATH)/bin"
```

If the Caido app isn't running, start it (Linux default install path: `/opt/Caido/caido`).

## 2. Authenticate (OAuth device flow — token never enters the chat)

```bash
CAIDO_URL=http://127.0.0.1:8080 caido-mcp-server login
```

A consent URL opens in the browser; the researcher approves; the token is stored under `~/.caido-mcp/tokens/` (keyed per CAIDO_URL). Tokens last ~7 days and auto-refresh via OAuth.

Verify:

```bash
caido-cli status -u http://127.0.0.1:8080
# Auth: OK ... Instance: OK (vX.Y.Z, linux)
```

**Never** ask the user to paste an access token into the conversation. If OAuth fails, the static token route exists (grab from Caido devtools console → `JSON.parse(localStorage.CAIDO_AUTHENTICATION).accessToken` → set as `CAIDO_ACCESS_TOKEN` env var when invoking the CLI) but OAuth is the clean default.

## 3. Isolate the program (one project per program)

Before scoping, make sure the program has its own Caido project — histories from different programs must never mix (they feed `listRequests` filters and the ID atlas).

```bash
caido-cli exec -u http://127.0.0.1:8080 -c '
const p = await caido.listProjects();
const existing = p.projects.find(x => x.name === "<program>");
if (existing) return JSON.stringify({ projectId: existing.id, reused: true });
const np = await caido.createProject({ name: "<program>" });
return JSON.stringify({ projectId: np.id, reused: false });'
```

Record `PROJECT_ID` in `session.conf`. Switching programs means switching projects too.

## 4. Lock the scope (the hard guardrail)

One scope object per program, **created — never assumed**: `updateScope` requires an existing id, so hardcoding `"1"` breaks on any instance where the program scope isn't id 1. Discover or create first, and store the returned id as `SCOPE_ID` in `session.conf`.

```bash
caido-cli exec -u http://127.0.0.1:8080 -c '
const scopes = await caido.listScopes();
let s = Object.values(scopes.scopes).find(x => x.name === "<program>");
if (!s) {
  s = await caido.createScope({
    name: "<program>",
    allowlist: ["example.com", "*.sub.example.com", "api.example.org"],
    denylist: ["outofscope.example.com"]
  });
} else {
  s = await caido.updateScope({ id: s.id, allowlist: ["example.com", "*.sub.example.com", "api.example.org"],
    denylist: ["outofscope.example.com"] });
}
const checks = {};
for (const h of ["example.com", "api.example.org", "outofscope.example.com", "unrelated.com"]) {
  const r = await caido.isInScope({ target: h }); checks[h] = r.inScope;
}
return JSON.stringify({ scopeId: s.id, checks });'
```

**The setup is only done when the checks pass:** every in-scope host `true`, every out-of-scope/unrelated host `false`. Run this verification every time the scope changes — and after every RESUME.

### 4b. Arm enforcement (`--enforce-scope`)

**Scope is advisory for outbound exec traffic by default.** The allowlist filters `listRequests` results, but `editRequest`/`sendRequest` will send anywhere unless the exec runs with the enforcement flag:

- **Hunting execs (anything that sends):** always `caido-cli exec … --enforce-scope`. It refuses any request to a host outside the project scope before the Replay session is created, fails closed when scopes can't be read, and withholds the scope-mutating tools so the agent cannot widen its own boundary.
- **Setup-time execs (scope creation, tamper rules):** run WITHOUT the flag — enforcement withholds the tools this phase needs. Switch on enforcement the moment setup ends.

If an exec unexpectedly fails with a scope refusal, that is the guardrail working — re-check the URL against the program page, not the flag.

Notes:
- Wildcards match one label (`*.example.com` covers `a.example.com`, NOT `a.b.example.com`). Edwards' stricter reading wins over any sibling skill's looser one (interop.md).
- The scope + `--enforce-scope` is the enforcement layer for everything the agent sends. The user's own browser outside the proxy is out of the agent's control — tell them to use Caido's Launch Browser for all testing.
- Path-scoped assets (`host/path/*`) can't be expressed in Caido scope — track them in `session.conf` and enforce manually per-request.

## 5. Encode the RoE as tamper rules

Read the program's required headers/UA **from the program page every time** — they vary per program:

| Example pattern | Implementation |
|---|---|
| `X-Program-Test: <uuid>` required | add-header rule |
| `X-Platform: <username>` required | add-header rule |
| `User-Agent: Mozilla/5.0 {username}` required | replace- UA rule |
| UA "Not applicable" / no header required | create nothing (an extra custom header can even skew cache-poisoning tests — leave traffic clean) |

```bash
# Add a required header (rules are created DISABLED — always toggle on)
caido-cli exec -u http://127.0.0.1:8080 -c '
const r = await caido.createTamperRule({ collection_id: "1", name: "PROGRAM test header",
  section: "requestHeader", operation: { kind: "add", name: "X-Program-Test", value: "<uuid>" } });
await caido.toggleTamperRule({ id: r.id, enabled: true });
const dry = await caido.testTamperRule({ raw: "GET / HTTP/1.1\r\nHost: example.com\r\n\r\n",
  operation: { kind: "add", name: "X-Program-Test", value: "<uuid>" }, section: "requestHeader" });
return JSON.stringify({ rule: r, dryrun: dry });'
```

Verify the dry-run output actually contains the header. For a UA **replacement** (when a program demands a specific UA), drop the `operation` object and use `match` + `replace` on the `User-Agent` header name.

**Ask the user to confirm the Match & Replace collection checkbox is ticked in the Caido GUI.** The agent cannot see or set the collection-level toggle, and unticked = rules silently not applied. Captured history shows the *client-side* (pre-rewrite) request — the rules fire on the *outbound* request; a dry-run + GUI confirmation is the proof it works.

## 6. Arm OOB callbacks (Caido 0.60+)

```bash
caido-cli exec -u http://127.0.0.1:8080 -c '
const s = await caido.oobSession({ createNew: true, tags: ["program-ssrf-test"] });
return JSON.stringify({ hostname: s.hostname, since: s.since });'
```

Record the hostname. When testing blind SSRF/XXE/oembed-style fetches, embed tagged canary URLs and check `caido.oobList({})` afterwards. Remember most programs exclude blind pingbacks without proven business impact — the callback proves the fetch, not the impact.

## 7. Start the live listener (background shell)

```bash
while true; do
  out=$(caido-cli exec -u http://127.0.0.1:8080 -c '
const r = await caido.waitForRequest({ untilCount: 1, waitMs: 55000, scopeId: "1" });
if (r.requests && r.requests.length) return JSON.stringify(r.requests.map(x => ({ id: x.id, ts: Date.now() })));
return "";' 2>/dev/null)
  [ -n "$out" ] && echo "$out" >> /tmp/opencode/<program>_live.log
done
```

Run it as a background process. It talks only to the local Caido API (no target traffic, no rate-limit impact) and gives real-time visibility while the user browses. The `waitForRequest` payload objects don't reliably carry host/path — use `listRequests` to inspect what arrived.

## 8. Write session.conf + initialize the ledger

See `references/compliance.md` for the exact format — including the new `PROJECT_ID` and `SCOPE_ID` fields. This file is the program's compliance contract, the state store, and the disclosure ledger. It must exist before the first target request.

Initialize the machine-checkable state in the same step (references/coverage-ledger.md):
- `coverage.jsonl` — one row per in-scope asset/surface, all `untested`
- `audit.jsonl` — empty; every outbound request appends here (scope verdict + rate evidence)

Setup is DONE only when: scope checks pass · tamper dry-run clean · hunting execs run with `--enforce-scope` · ledger files exist.

## Fallback: no Caido available

If Caido can't be installed and the program permits basic automated tooling, degrade to compliant curl:

```bash
curl -s -m 30 -A "<required UA or Mozilla/5.0 <username>>" -H "<required header>: <value>" \
  -w "%{http_code} %{size_download}B %{time_total}s <url>\n" "https://target/path"
sleep 1   # never below the program's rate cap; default 1 req/s
```

Sequential only, one request per invocation, headers per RoE, scope enforced by manual review of every URL before sending. This mode cannot pass CAPTCHA/challenge walls — those need a real browser (tell the user which URLs to open) or the Caido flow above.
