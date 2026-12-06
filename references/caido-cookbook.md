# Caido CLI Cookbook — Verified Snippets and Gotchas

All snippets use `caido-cli exec -u http://127.0.0.1:8080` (local Caido API calls — these do NOT count against program rate limits; only `editRequest`/`sendRequest` hit the target). Assume `export PATH="$PATH:$(go env GOPATH)/bin"`. Verified against caido-mcp-server v4.8.0.

## Enforce-scope — the flag that makes scope real

Scope is **advisory** for outbound exec traffic by default. The flag turns it into a hard boundary:

```bash
caido-cli exec -c '…hunting script…' --enforce-scope
```

- Refuses any `editRequest`/`sendRequest`/batch/race/WS send to a host outside the project scope, BEFORE a Replay session is created; fails closed if scopes can't be read.
- **Withholds scope-mutating tools** (`createScope`, `updateScope`, `deleteScope`, `createProject`, …) so a running hunt cannot widen its own boundary — which is why setup-time execs run WITHOUT it and hunting execs ALWAYS run with it.
- The listener/`waitForRequest`/`listRequests`/OOB calls are read-only against local state; they don't need the flag but don't suffer from it.

If a send fails with a scope refusal — that's the guardrail working. Re-check the URL against the program page, not the flag.

## Rate-cap accounting (agent-side counter)

Sequential spacing alone isn't accounting — the user's browser shares the same budget. Track sends in `audit.jsonl` (one line per request: `{ts, host, url, method, via, scope, cap_ok}`) and check the sliding window before sending:

```bash
# requests sent in the last 60s ( jq over the audit log )
jq -s --arg since "$(date -u -d '60 seconds ago' +%FT%T)" \
  '[.[]|select(.ts > $since)]|length' audit.jsonl
```

If that count ≥ `RATE_LIMIT_RPS × 60`, wait. When the user is actively browsing through the proxy, hold headroom (halve your effective rate). The listener and `listRequests` calls are local — they never count.

## Output parsing gotchas (learn these before anything else)

1. **The CLI double-JSON-encodes exec results.** Stdout's last line is a JSON *string* containing the JSON. Parse twice:
   ```python
   import json
   raw = open("out.json").read().strip().split("\n")[-1]
   data = json.loads(json.loads(raw))
   ```
2. **32KB output cap per exec.** Any large body must be fetched in slices:
   ```javascript
   const q = await caido.getRequest({ ids: ["123"], include: ["responseBody"],
     bodyLimit: 28000, bodyOffset: 28000*n });
   ```
   The result shape differs by call: multiple ids → `{requests: [...]}`; with `bodyOffset` → `{id, response}` directly. Handle both.
3. **The sandbox hard timeout is 30s.** Loops of slow requests inside one exec will die. Batch ≤4 network requests per exec (replays take ~3-4s each), or move long loops to a background shell.
4. **Exec call/memory caps:** max 50 `caido.*` calls and ~100 weighted requests per script. Split big scans into multiple exec runs (write the scan script to a file, slice the file list).

## listRequests — the API that works

```javascript
const r = await caido.listRequests({
  scopeId: "1",                       // ALWAYS pass scopeId — keeps results in-program
  httpql: 'req.method.eq:"POST" AND req.path.cont:"/api/"',
  limit: 25, order: "desc", orderBy: "id",
  fields: ["host","path","responseLength"]   // valid enum ONLY: createdAt, host, path,
                                             // query, source, responseLength, roundtripTime
});
```

**The `fields` enum does NOT include `method` or `status`** — passing them fails the whole call with a validation error. (The `orderBy` enum DOES accept `method` and `statusCode` — filtering and sorting are different knobs.) Get method/status from `getRequest` or from HTTPQL filters. The `snippet` parameter exists but is unreliable — prefer slice reads.

**HTTPQL that works:** `req.host.eq:"x"`, `req.path.cont:"y"`, `req.method.eq:"POST"`, `req.body.cont:"z"`, `res.status.eq:"404"` (for finding past probes), combined with ` AND `.

## getRequest — reading history

```javascript
const q = await caido.getRequest({
  ids: ["123"],                        // ARRAY
  include: ["requestHeaders","responseHeaders","requestBody","responseBody"],
  bodyLimit: 2000                      // default 2KB; raise as needed, slice if >32KB total
});
```

Auth headers (Authorization, Cookie) come back **redacted** — that's by design. You don't need to see them: replay through `editRequest` preserves them internally.

## editRequest — the workhorse replay

Modifies and resends a CAPTURED request, preserving its auth/cookies:

```javascript
const p = await caido.editRequest({
  requestId: "123",                   // a captured request id
  host: "api.example.com",             // optional — retarget within scope
  path: "/v1/things/99999",            // the IDOR probe
  method: "OPTIONS",                   // discover allowed methods
  setHeaders: { "X-Program-Test": "<uuid>" },   // belt-and-braces on required headers
  body: '{"key":"value"}'              // optional
});
// p.statusCode, p.response.body, p.response.fingerprint (title, contentType, notableHeaders)
```

Rules of use:
- One `editRequest` per probe, spaced `await new Promise(r=>setTimeout(r,2000))` between sequential probes in the same script. Each replay roundtrip is ~3-4s — already near 1 req/s.
- **Token freshness matters.** Bearer tokens expire (sometimes minutes; logging into a second account can revoke the first). If a replay that previously worked suddenly 401s, the token went stale — have the user re-login and capture fresh, then replay from the NEW capture immediately.
- `fingerprint.notableHeaders` is the fastest way to read server/cache headers without pulling all headers.

## sendRequest — fresh raw requests

```javascript
const p = await caido.sendRequest({
  raw: "GET /purchases/ HTTP/1.1\r\nHost: dealer.example.com\r\nUser-Agent: Mozilla/5.0\r\nConnection: close\r\n\r\n",
  host: "dealer.example.com", tls: true, includeBody: true, bodyLimit: 2000
});
```

**Signature gotcha:** it does NOT take `method`/`url` — the method lives in the `raw` first line. It also accepts `curl:` (a pasted cURL command), `collectionId`/`name`/`marker` (file the probe into a named collection for the report's evidence pack), and `useCookieJar` (off by default — keep it off unless a flow genuinely needs cookie continuity, and say so in the ledger). The Caido scope still enforces the target **when the exec runs with `--enforce-scope`** — without the flag the scope is advisory.

## Tamper rules (Match & Replace)

- `createTamperRule({collection_id:"1", name, section:"requestHeader", operation:{kind:"add", name, value}})` — adds a header.
- For replacing an existing header's value: omit `operation`, pass `match` (header name) + `replace` (new value).
- **Rules are created disabled** → `toggleTamperRule({id, enabled:true})`.
- Always `testTamperRule` dry-run to confirm the transformation, and have the user confirm the collection's checkbox in the GUI.

## OOB (Caido 0.60+)

```javascript
const s = await caido.oobSession({ createNew: true, tags: ["ssrf-probe-1"] });
// s.hostname → the callback domain; s.canaries → tagged URLs
const l = await caido.oobList({});     // check for callbacks after a probe
const w = await caido.oobWait({ protocol: "HTTP", untilCount: 1, waitMs: 25000 });
```

## Batch / race tools — exist, and are fenced

The toolkit ships parallel primitives. Under Edwards they are fenced, not forbidden:

```javascript
// batch — parallel replay (max 50). NEVER against a capped program.
const b = await caido.batchSend({ requests: [...], concurrency: 2, includeBody: true });

// race — synchronized last-byte / single-packet burst for race-condition classes
const r = await caido.racePipeline({ host, requests: [...], strategy: "single-packet", tls: true });
const w = await caido.raceWindowSend({ host, tls: true, requests: [...] });
```

The fence (constitution rule 3 + 7):
- Programs with a stated rate cap: batch/race tools are **never** used — no exception.
- Programs silent on rate (cap = 1 req/s default): still no batch; a race test is permitted **only** when (a) the surface is a "once-only" guard on YOUR OWN account, (b) the burst is small (5–10 requests, not 50), (c) it's stated aloud before firing and logged in the ledger, and (d) the program's exclusions don't forbid load/flurries.
- Anything that would stress production: park the class with "needs burst tooling, program posture forbids" and move on.

## WebSocket tools (Caido 0.59+)

```javascript
const s = await caido.wsConnect({ host, tls: true, path: "/ws", headers: {...}, sessionId: "..." });
const m = await caido.listWsMessages({ stream_id: "...", limit: 50 });     // read-only, history
const d = await caido.setWsMessageDraft({ id, payload, direction: "CLIENT", format: "TEXT" });
const c = await caido.wsRead({ sessionId, untilCount: 1, waitMs: 20000 }); // long-poll for replies
await caido.wsClose({ sessionId });
```

WS endpoints are second-tier surfaces with their own authz: enumerate streams (`listWsStreams`, read-only), replay frames from captured history, and test cross-account reads the same way as REST. Same rate cap, same ledger, `--enforce-scope` applies.

## Sandbox helpers (`util.*` / `store.*`)

Every exec script also gets pure-Go helpers — no shell round-trips needed:

```javascript
util.base64Encode / base64Decode / urlEncode / urlDecode / hexEncode / hexDecode / sha256 / jwtDecode
store.get / set / delete / keys / clear   // 2 MiB scratchpad, auto-cleared on project switch
```

`util.jwtDecode` powers the JWT recipe locally (decode alg/kid/claims — never forge). `store` holds cross-exec state within a program session (ID atlas fragments, cursor positions) — but session.conf/coverage.jsonl stay the durable stores.

## waitForRequest — live capture

```javascript
const r = await caido.waitForRequest({ untilCount: 1, waitMs: 55000, scopeId: "1" });
```

Result objects carry ids reliably, host/path unreliably — follow up with `listRequests`. Run the wait-loop in a background shell for a persistent listener.

## Background-shell patterns

Long loops (port sweeps, big file slicing, listeners) exceed the 30s exec cap → run as background shell commands writing to files under a temp dir, then read the files. Never let a long loop send target traffic faster than the program's rate cap — build `sleep` into the loop.

## Recon helpers around the CLI

- `dig +short <host>` before probing — RFC1918 answers (10.x, 192.168.x, 172.16-31.x) mean internal-only: log, skip, don't waste requests.
- `crt.sh` CT mining: `curl -s "https://crt.sh/?q=%25.<domain>&output=json"` — rate-limits (429) quickly; space retries, run in background.
- Direct raw-IP scope entries (some programs list IP ranges): probe 80/443 first; dead there means SNI-gated, non-web, or firewalled — a light `nmap -Pn -T2 --top-ports 100` in a background shell is the discriminator, if program rules permit scanning.
