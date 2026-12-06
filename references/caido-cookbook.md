# Caido CLI Cookbook — Verified Snippets and Hard-Won Gotchas

All snippets use `caido-cli exec -u http://127.0.0.1:8080` (local Caido API calls — these do NOT count against program rate limits; only `editRequest`/`sendRequest` hit the target). Assume `export PATH="$PATH:$(go env GOPATH)/bin"`.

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

**The `fields` enum does NOT include `method` or `status`** — passing them fails the whole call with a validation error. Get method/status from `getRequest` or from HTTPQL filters. The `snippet` parameter exists but is unreliable — prefer slice reads.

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

**Signature gotcha:** it does NOT take `method`/`url` — only `raw` (+host/port/tls). The Caido scope still enforces the target (`--enforce-scope` semantics apply on sends).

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
