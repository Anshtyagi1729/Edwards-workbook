# Capture & Hunt — The Proxy-Native Playbook

How to hunt when the browser is human and the requests are agent-crafted. This is the pattern that works on modern SPA targets behind anti-bot walls, and for authenticated APIs whose tokens you must never need to see.

## CAPTURE phase — user drives, agent maps

### When to use
- Any CAPTCHA/challenge-walled app (Cloudflare managed challenges, custom "captcha box" walls). The agent **never** fights these — the browser passes them legitimately, and the captured session replays onward.
- SPAs whose API surface is invisible until exercised.
- Registration and account-setup flows (the user types, OTPs, and pays-abandons; the agent captures).

### The loop
1. User opens **Caido → Launch Browser** (preconfigured proxy + CA; no manual setup).
2. User performs the flow. The background listener logs scoped traffic.
3. Agent reads the captures (local API calls only) and builds:
   - **Endpoint map:** host, method, path, param shapes, response fingerprints.
   - **ID atlas:** every identifier type observed (customer ids, subscription ids, order ids, UUIDs) — with the format (epoch-ms? sequential? UUID?) and which account owns which value.
   - **Auth model:** header vs cookie, token audience, namespace separation.
4. Agent reports the map and proposes probe hypotheses, ranked.

### Reading captures well
- `listRequests` with `scopeId` + HTTPQL to slice by host/path/method/body-content.
- `getRequest` with `include` for headers/bodies; auth headers stay redacted — GOOD, you don't need them.
- Big pages: slice with `bodyOffset`; parse the double-JSON output; grep locally.
- **Shared budget:** the user's browser and your replays hit the same rate cap. When the user is actively browsing, halve your send rate and check `audit.jsonl`'s sliding window before each send (cookbook §Rate-cap accounting).

### Replay verification (do this once per surface, before trusting tamper rules)
`testTamperRule` proves the rule transforms a raw string — NOT that Replay API sends get rewritten, and captured history shows the client-side (pre-rewrite) request. So on the first replay of every surface:

1. Replay a request to an endpoint that echoes headers or produces an observable header-dependent behavior (an echo/debug endpoint, or your own OOB host).
2. Inspect the *response side* for proof the required header arrived (e.g. the OOB callback logs it, or the echo shows it).
3. If tamper rules don't fire on replay sends, stop relying on them for agent traffic — bake the header into every `editRequest` via `setHeaders` (belt-and-braces anyway) and note the finding in the session.conf.
4. Record the result once per surface in `session.conf` (`TAMPER_ON_REPLAY=yes/no`) so later sessions don't re-derive it.

## HUNT phase — replay discipline

All crafted requests via `editRequest` on a fresh capture (auth preserved internally) or `sendRequest` with raw HTTP. One probe → one assessment → ledger update. Spacing ≥ the program cap.

### 1. Authz / IDOR / BOLA (the highest-yield class on account-based programs)

Ordered by hit-rate on real programs:

1. **Detail routes:** `/things/{id}` — confirm the route with YOUR id first (200 = route exists), then a foreign id.
2. **Sub-resources:** `/things/{id}/settings`, `/things/{id}/invoices` — new route shapes on old APIs often miss the parent's authz.
3. **Collection filters:** `/things?owner_id={foreign}` — caller-scoped collections usually return empty on foreign filters (kill), but verify.
4. **Identity-override params:** `?customer_code=`, `?account_id=`, body fields like `{"customer_id": ...}` — services that derive identity from the token IGNORE these (kill), services that trust them leak.
5. **Cross-namespace/cross-brand:** shared API gateways hosting multiple brands (`/jim/...` vs `/mv/...` prefixes, or versioned prefixes) — can brand A's token read brand B's records? Also: old dated API versions (`/20250101/`) that predate newer scope checks — check if old versions resolve anything at all.
6. **Method surface:** `OPTIONS` on your own resources to enumerate write methods before considering any write probe. Never write to resources you don't own.

**The two-own-accounts pattern (use it whenever cross-account proof is needed):**
- Register A and B with plus-suffixed alias emails.
- Capture both sessions; read B's resource IDs from history (local).
- ONE probe: A's capture → B's resource id.
  - `200` + B's data → confirmed IDOR, PoC involves zero strangers, STOP testing, go to VALIDATE. Do not pull more records.
  - `403/404` → authz holds (404-instead-of-403 is the good pattern — it hides existence). Kill.
- Ambiguous result (`404` on a *guessed* id) → don't brute-force the difference; get a known-existing foreign id via the second account.
- Token staleness: re-login and replay from the NEW capture immediately.

### 2. Business logic

- Order/subscription state: allowed methods, then (only on YOUR OWN resources) whether state can be flipped without completing payment.
- Cancellation/refund flows (dedicated cancellation APIs are separate services with separate authz — high value).
- Quantity/price/coupon params; multi-step wizards where later steps trust earlier client-side state.
- Payment abandonment flows: what still works after abandoning at payment?

### 3. XSS

- **Reflection encoding check first:** one probe containing `"` `<` `>` `&` + a unique marker. Read ALL reflection contexts from the response slice (value="", href, JSON settings, attribute entities). Everything entity/URL/JSON-encoded = kill, move on.
- **DOM sink audits:** slice-read the custom JS bundles, regex the sinks (`innerHTML=`, `document.write`, `.html(`, `insertAdjacentHTML`, `eval`, `new Function`, `javascript:`, postMessage listeners), then trace each sink's source. Library-internal sinks (countUp, MSAL, intl-tel-input, core widgets) are kills. Developer frameworks with built-in escaping (e.g. platform i18n functions escaping `@`-placeholder args) count as SAFE sinks — verify the placeholder form in the framework docs before declaring.
- `unsafe-inline` CSP is impact-amplifier for any injection found, not a finding itself.
- **JS doctrine (full mandate, delegates to `jsmax` under the clamp):** the custom bundle read is never grep-only. Beautify, read every custom file end-to-end, pull source maps (a `.map` that 200s is full original source), enumerate the webpack runtime's chunk-id map for LAZY chunks no crawler triggered, and diff wayback-era bundles against live ones — endpoints "removed" from current JS are often still live server-side. Vendor bundles get read too: they leak endpoints, keys, and internal hostnames. `jsmax` owns the fetch-batch-read workflow; Edwards owns confirming any hit with ONE compliant request.

### 4. Second-tier services

Notifications, preference flags, chat, vouchers/tickets, internal-labeled routes exposed publicly (`/v1/internal/...`) — often built by separate teams. Test identity-override params and cross-account reads here even when the main API is clean.

### 5. Uploads

Prove reachability or kill: try the public files path AND the private-stream path for the stored file. Unreachable + correct content-type behavior = kill (program rules typically exclude uploads without existence proof). If reachable, check how it's SERVED (content-type, nosniff) before claiming XSS.

### 6. CVEs on fingerprinted software

Fingerprint (title, meta build-version, Server header) → check public advisories (web search) → map CVEs to the program's exclusion list (DoS-class usually excluded; embargo windows on fresh ones; "out of date without PoC" excluded). Only pursue if a compliant PoC is realistic. Note the version in the ledger for future advisory-watching even when nothing is actionable now.

## Kill discipline

- A kill is recorded with: surface, method, verdict, request ids, one-line evidence. Kills prevent re-testing next session — they're the session's most valuable output when no findings land.
- 20-minute rotation per surface; parked vs killed is an explicit decision.
- The war board (`coverage.jsonl` — references/coverage-ledger.md) is updated at every state change; delegated sibling work lands there too.
