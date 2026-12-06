# Vuln Recipes — Per-Class Replay Playbook (Caido-Native)

One compact recipe per class: the signal that suggests it, the compliant replay probe(s), and the verdict logic. Depth references live in the platform's broader vuln-class libraries; this file is the "how do I actually probe it through Caido" layer.

**Universal rules for every recipe:**
- All probes via `editRequest` (auth preserved) or `sendRequest` (raw), spaced to the program's rate cap, with the exec run under `--enforce-scope`, and each send appended to `audit.jsonl`.
- One probe → one assessment → ledger update. Aggression dial sets how many hypotheses per surface, never the compliance.
- Payloads are benign and unique (`probe-<random>`); impact markers (`alert()` with your handle) only at PoC stage, on your own accounts. PoC-grade payloads come from `security-arsenal` under the clamp (interop.md).
- Every recipe ends at a **depth pointer**: where the sibling skill owns the escalation tables, bypass lists, and paid patterns. Edwards owns the compliant first probe and the verdict logic; the sibling owns the depth.

---

## IDOR / BOLA
**Signal:** authenticated API, ID-bearing routes (`/things/{id}`), numeric/epoch IDs, collections.
**Probes:** (1) own-ID detail route → 200 confirms route; (2) second-account ID via the two-own-accounts pattern; (3) sub-resources + collection filters + identity-override params; (4) cross-namespace + old API versions.
**Verdict:** 200 + foreign data = finding (STOP at one record); 403 = explicit denial; 404 on known-existing foreign ID = hidden-existence pattern (kill, note the good design).

## Reflected XSS
**Signal:** any user input rendered in HTML — search boxes, filters, sort params, error messages, URL paths.
**Probes:** single encoding probe (`x"y<z>&w=mark1`) → read EVERY reflection context from the response slice: `value=""` attributes, href/src, JSON settings blocks, entity-escaped attributes.
**Verdict:** raw `<`/`"` in an HTML context = escalate to marker PoC; entity/URL/JSON-encoded everywhere = kill. Value-attribute context escaping `<>&"` is the usual kill.

## DOM XSS
**Signal:** custom JS bundles, SPA routers, hash/query readers, postMessage listeners.
**Probes:** static taint audit — slice-read bundles, regex sinks (`innerHTML=`, `document.write`, `.html(`, `insertAdjacentHTML`, `eval`, `new Function(`, `javascript:` URIs, message listeners), then trace each sink's source.
**Verdict:** library-internal sinks (countUp, MSAL, autocomplete widgets) = kill; framework-escaped placeholders (e.g. `@`-args in i18n functions) = kill; user-controllable source → sink = live, build a hash/param PoC in the user's browser.

## Business Logic
**Signal:** multi-step flows (order → pay → fulfill), cancellation/refund services, quantity/price/coupon params, wizards trusting client state.
**Probes:** OPTIONS on own resources (method surface); state-change attempts only on YOUR OWN unpaid/cancelled items; parameter tampering (price=1, quantity=-1, coupon reuse) on own carts.
**Verdict:** state flips without completing the real flow = finding; validation holds = kill. Never touch other users' transactions.

## SSRF
**Signal:** URL-accepting params (webhooks, importers, oembed, PDF generators, avatar-by-URL), redirect handling.
**Probes:** canary URL from the armed OOB domain → `oobList` after. Then assess business impact (internal fetch, metadata, internal port differentiation) — a bare pingback is excluded on most programs.
**Verdict:** callback + internal-only resource reached = finding; callback only = park (check program's SSRF wording); no callback = kill.

## File Upload
**Signal:** managed-file widgets, profile avatars, document attachments.
**Probes:** upload benign labeled file; capture the Ajax response (FID/URL); probe public path AND private-stream path for reachability; if reachable, check serving content-type + nosniff; filename-encoding probe (`fx<b>"probe".txt`) on the rendered widget.
**Verdict:** reachable + wrong content-type or unescaped filename = finding; reachable + correct serving = kill; unreachable = kill (excluded without existence proof).

## GraphQL
**Signal:** `/graphql`, `/api/graphql`, graph-shaped JSON.
**Probes:** introspection query (1 request) → if open, query only your own test objects; alias/batching only within rate cap; check authz on node lookups by ID (relay node pattern = BOLA).
**Verdict:** cross-account object fetch = finding; introspection alone = usually excluded (check program list); depth/batch abuse = skip (DoS-adjacent).

## Cache Poisoning / Web Cache Deception
**Signal:** CDN/Varnish layers (`X-Cache`, `age`, `cf-cache-status`), `cache-control: public` on personalized content.
**Probes:** header forensics on captures (zero traffic): which responses are publicly cached, what varies (`Vary: Cookie`?), does anything unkeyed get reflected? For authenticated endpoints many programs accept poisoning only when valid with CHANGING auth headers — verify the cache honors auth variance.
**Verdict:** unkeyed input reflected into a shared-cached response = finding; all reflection keyed / no unkeyed inputs = kill. WCD needs authenticated pages — on unauth-only targets it's structurally dead.

## Race Conditions
**Signal:** one-time actions (claims, votes, transfers, coupon use, follow).
**Probes:** CAREFUL — most programs' rate limits make classic burst racing non-compliant. Prefer: endpoint-level analysis (is there a token/lock?), then at most a small, spaced, documented sequence on your own account.
**Verdict:** duplicate fulfillment with a compliant sequence = finding; otherwise note as "needs burst tooling, program cap forbids" and park.
**When the program posture permits a minimal test:** `caido.racePipeline` / `caido.raceWindowSend` (cookbook) — 5–10 identical "should-succeed-once" requests on YOUR OWN account, stated aloud before firing, logged in the ledger. More than one success = race. Depth: `johnwick` race-conditions (limit-overrun, verification-bypass, quota patterns; H2 single-packet technique).

## SQLi / NoSQLi
**Signal:** any param reaching a query — `search/filter/sort/order/id/q/limit`, JSON body fields, GraphQL string args, **logged headers** (`X-Forwarded-For`, UA, Referer) that hit a query = second-order SQLi.
**Probes (manual fingerprint first, spaced at cap):** error-provoker (`'` `"` `\`) → boolean pair (`' OR '1'='1` vs `' AND '1'='2` — diff the responses) → time-based confirmer, SHORT delays only (`' AND SLEEP(3)-- -` / `pg_sleep` / `WAITFOR DELAY`) with minimal count. UNION only after column count via `ORDER BY`. NoSQL: `{"username":{"$gt":""}}` body, `user[$ne]=x` query operator, `{"$where":"…"}`.
**Verdict:** real rows / DB version / auth bypass = finding; bare error string = N/A (kill — validation.md). Time-based without any data proof = downgrade. WAF/filter bypass tables and per-DBMS escalation (file read, `xp_cmdshell`) delegate to `web2-vuln-classes` / `johnwick` sqli under the clamp; sqlmap/ghauri only if `AUTOMATED_TOOLING` permits, fed the manually confirmed DBMS + param.

## SSTI
**Signal:** template-rendered fields — email templates, invoice/PDF generators, markdown renderers, profile "signature", name-in-email flows.
**Probes:** math-differentiation first: `${7*7}` / `{{7*7}}` / `<%= 7*7 %>` / `#{7*7}` — the variant that renders `49` names the engine; then a benign engine-specific marker. Space probes; never ship a payload that executes system commands until the engine is confirmed AND the program's worst-case list includes RCE.
**Verdict:** `49` reflected where text should be = escalate to engine fingerprint + PoC on your own account; no rendering = kill. Engine → exploit tables: `johnwick` ssti / `web2-vuln-classes`.

## XXE
**Signal:** XML/SVG/DOCX/PPTX/SOAP/SAML intake — file uploads with XML formats, `Content-Type: application/xml` endpoints, SSO assertion processing.
**Probes:** classic file read (`<!ENTITY xxe SYSTEM "file:///etc/passwd">`) inside the upload's XML skin; blind/OOB variant via the armed OOB domain (`caido.oobSession` canary in an external entity → `oobList`). DOCX/SVG = repack with the entity in `word/_rels/document.xml.rels` / SVG DOCTYPE.
**Verdict:** file content returned = finding (one file, prove scope); OOB callback alone = park (check the program's pingback wording); both rejected = kill. Payload tables: `security-arsenal` XXE section; deep chains (SOAP/SAML): `johnwick` xxe.

## HTTP Request Smuggling
**Signal:** front/back-end proxy pairs (CDN → origin), CL+TE headers both present, HTTP/2 downgrades, WAF in front.
**Probes:** timing first — a delayed response reveals the parser split (CL.TE probe with `Content-Length: 6` + `Transfer-Encoding: chunked`). Differential confirmation only with your OWN second session as the "victim" — smuggling can hit other users, so the confirm step stores YOUR request, never theirs.
**Verdict:** desync proven by capturing your own second session's request = escalate (auth-bypass/cache chain); single odd 400/timeout = signal only, park. This class can degrade production — if the program excludes disruption or you can't isolate the victim session, park it. Deep: `johnwick` request-smuggling (paid patterns, H2.CL, TE.TE obfuscations).

## CORS
**Signal:** `Access-Control-Allow-Origin` on authenticated, sensitive endpoints; Origin reflection.
**Probes (capture-side first, zero traffic):** grep past captures for ACAO headers; then ONE replay with `Origin: https://evil.example` (your controlled domain, in-scope-neutral) per endpoint. Check `Allow-Credentials` + wildcard combos.
**Verdict:** reflected origin + credentials on a sensitive endpoint = chain to a proven PII read (conditional-valid; validation.md); wildcard `*` without credentials, or on non-sensitive data = kill. Deep: `argus /cors`, `omni-killchain` cors-postmessage.

## Auth / OAuth / ATO (supersedes the JWT-only entry)
**Signal:** OAuth/OIDC callbacks, SAML SSO, JWTs in captures, password-reset flows.
**Probes (own accounts only, decode locally — `util.jwtDecode`):**
- `redirect_uri` variants: suffix/prefix (`target.com.evil.com`), subdomain, `@`-userinfo, path traversal, open-redirect-on-allowlisted-host chain — one replay each, spaced.
- `state` missing/reused → login CSRF/link-stitching; `response_type` switch; PKCE downgrade.
- JWT: decode `alg`/`kid`/claims; `alg:none` and RS256→HS256 confusion probes only where the program accepts token-manipulation research; never crack secrets.
- Reset flow: host-header poisoning (`Host`/`X-Forwarded-Host` reflection into the link), token single-use check on your own account, token-in-response, email-parameter injection.
**Verdict:** code/token landing on attacker-controlled host, or full control of a second account = finding (ATO = critical tier); theoretical redirect acceptance without a captured code = downgrade/kill. Deep: `johnwick` auth-attacks (OAuth/SAML/XSW, identifier-reuse pattern).

## Prototype Pollution
**Signal:** query-string/JSON merge endpoints, client-side `merge/extend/Object.assign(…, user)` patterns in bundles, `__proto__` accepted in bodies.
**Probes:** `?__proto__[polluted]=yes` / JSON `{"__proto__":{"polluted":"yes"}}` on your OWN account; verify the effect client-side (one gadget: config/flag flip) before claiming.
**Verdict:** observable gadget (client config, XSS, auth-flag) = finding; blind merge acceptance with no gadget = park. Sinks + gadget chains: `web2-vuln-classes` prototype-pollution section.

## Host Header Injection
**Signal:** `Host`/`X-Forwarded-Host` reflected into password-reset links, redirects, cache keys, password-reset emails.
**Probes:** replay your OWN reset request with `X-Forwarded-Host: <your-oob-host>`; check the email/link (your own inbox) for the attacker host.
**Verdict:** reset token delivered to your host = ATO chain (conditional-valid → critical); reflection without a delivery = kill/park. Host-header cache poisoning chains to the cache recipe.

## 403/401 Bypass
**Signal:** authenticated area you can't reach; admin paths returning 403.
**Probes (one replay each, spaced):** `X-Original-URL` / `X-Rewrite-URL` headers, path confusion (`/admin/./`, `//admin`, `/%2e/admin`, case variants), verb tampering (`OPTIONS`/`PATCH` on the same path), trailing-slash/semicolon tricks, versioned-path siblings (`/v1/admin` vs `/v2/admin`).
**Verdict:** reachable with different authorization = BAC finding (then hunt what the surface exposes — IDOR/BFLA); all variants reflect the same denial = kill. Full matrix: `johnwick` bypass-403.

## WebSocket
**Signal:** `ws://`/`wss://` endpoints in captures, socket handshake upgrades.
**Probes (Caido WS tools, cookbook):** enumerate `listWsStreams` → read captured frames `listWsMessages` → replay YOUR OWN frames via `setWsMessageDraft`; cross-account test = your session A reading a frame/resource belonging to your session B. Server-push races read via `wsRead` long-poll.
**Verdict:** cross-account data over WS = finding (same one-record cap); proper per-session authz = kill. WS often skips REST-side authz entirely — never assume the API is clean because the HTTP layer was.

## Open Redirect
**Signal:** `?url=`, `?next=`, `?redirect=`, logout flows, link handlers.
**Probes:** absolute-URL substitution + scheme tests (`//evil`, `javascript:` — check program exclusions; many exclude redirect-without-impact).
**Verdict:** offsite redirect reachable from an auth/link flow with token or state in the URL = finding; bare redirect = usually excluded, kill.

## Subdomain Takeover
**Signal:** NXDOMAIN/CNAME-to-dead-service hosts in CT data within wildcard scope.
**Probes:** resolve; CNAME fingerprint vs. takeover-service signatures; claim only if the program allows actual takeover proof (most require it).
**Verdict:** dangling + claimable service + you can register the claim = finding; anything less = kill/park per program wording.

## Info Disclosure / Debug
**Signal:** verbose errors, stack traces, debug headers (`X-Request-Id`, build versions), exposed internal paths, `.env`-style paths.
**Probes:** capture-side analysis first; only then targeted fetches of config-ish paths within scope.
**Verdict:** sensitive data (credentials, internal topology, user data) = finding; banner/version alone = excluded, kill.

## CSRF
**Signal:** state-changing endpoints without tokens; cookie-auth apps.
**Probes:** verify token requirement by replaying your own captured state-change with the token stripped (on YOUR OWN account/objects only).
**Verdict:** tokenless + meaningful impact (email change, etc.) = finding; "no or low impact" = excluded, kill.

## MFA / 2FA Bypass
**Signal:** login flows with OTP steps.
**Probes:** flow analysis from captures (response of OTP step pre-verification? session state before completion?); test on your own account only.
**Verdict:** authenticated state reachable before OTP completion = finding; clean step-gating = kill.

---

## Excluded-class quick check (before hunting any class)
Cross-reference the program's out-of-scope list each session. The frequent exclusions: missing headers/cookie flags, self-XSS, verbose errors without sensitive data, CORS on non-sensitive endpoints, rate-limit issues, email enumeration, blind pingbacks, uploads without existence proof, session-invalidation issues, CDN/origin bypass, DoS of any kind. Hunting an excluded class is wasted budget — check first.
