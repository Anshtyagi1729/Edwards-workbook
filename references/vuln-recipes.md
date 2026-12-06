# Vuln Recipes — Per-Class Replay Playbook (Caido-Native)

One compact recipe per class: the signal that suggests it, the compliant replay probe(s), and the verdict logic. Depth references live in the platform's broader vuln-class libraries; this file is the "how do I actually probe it through Caido" layer.

**Universal rules for every recipe:**
- All probes via `editRequest` (auth preserved) or `sendRequest` (raw), spaced to the program's rate cap.
- One probe → one assessment → ledger update. Aggression dial sets how many hypotheses per surface, never the compliance.
- Payloads are benign and unique (`probe-<random>`); impact markers (`alert()` with your handle) only at PoC stage, on your own accounts.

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

## Race Conditions
**Signal:** one-time actions (claims, votes, transfers, coupon use, follow).
**Probes:** CAREFUL — most programs' rate limits make classic burst racing non-compliant. Prefer: endpoint-level analysis (is there a token/lock?), then at most a small, spaced, documented sequence on your own account.
**Verdict:** duplicate fulfillment with a compliant sequence = finding; otherwise note as "needs burst tooling, program cap forbids" and park.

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

## JWT / Session / Auth
**Signal:** JWTs in captured traffic (decode locally — no forging), session cookies, refresh flows, password reset.
**Probes:** decode + note `alg`, `kid`, claims, expiry; replay own token across services/brands (audience confusion); reset-flow analysis (token single-use? user enumeration is commonly excluded); NEVER crack secrets or forge signatures without a clear compliant path.
**Verdict:** token valid on unintended service with elevated scope = finding; proper audience separation = kill.

## Cache Poisoning / Web Cache Deception
**Signal:** CDN/Varnish layers (`X-Cache`, `age`, `cf-cache-status`), `cache-control: public` on personalized content.
**Probes:** header forensics on captures (zero traffic): which responses are publicly cached, what varies (`Vary: Cookie`?), does anything unkeyed get reflected? For authenticated endpoints many programs accept poisoning only when valid with CHANGING auth headers — verify the cache honors auth variance.
**Verdict:** unkeyed input reflected into a shared-cached response = finding; all reflection keyed / no unkeyed inputs = kill. WCD needs authenticated pages — on unauth-only targets it's structurally dead.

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
