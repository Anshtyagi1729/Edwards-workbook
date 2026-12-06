# Advanced Hunting — Chaining, Signed Requests, GraphQL, CI/CD, Cloud Payout Routing

The escalation layer. Read when a finding lands low, when replay fails on signed requests, when GraphQL/CI-CD/cloud surfaces appear, or when deciding where the next hour of budget goes for maximum payout.

---

## A. BUG CHAINING — low → critical

**The only question that matters:** if bug A works, what sits next to it that A makes reachable?

### The 10-question chain filter (run before investing)
1. Does A grant access to anything (data, tokens, state) that B needs?
2. Does A execute in a context B can use (same origin? same session? same tenant)?
3. Is B a *different* root cause (same-cause findings get consolidated)?
4. Can the chain be walked by ONE attacker account, no victim action?
5. Does the chain survive the program's exclusions at EVERY step?
6. Is the final impact on the program's worst-case list?
7. Is each step individually reproducible?
8. Does the chain respect the aggression dial's probe budget?
9. Would a triager understand it in one diagram? (draw it)
10. Is the 30-minute chain clock still running? (stop at 30 — finish the report or park it)

### The highest-yield chain shapes
- **IDOR read → account data → stored content rendered elsewhere → stored XSS → session theft** (read becomes takeover)
- **SSRF → cloud metadata → credentials → API access** (fetch becomes infrastructure)
- **Open redirect → OAuth callback → token capture** (redirect becomes ATO — only where OAuth ATO isn't excluded)
- **Upload reachability → wrong content-type → stored XSS on the main origin** (file becomes session)
- **Self-XSS + CSRF into the profile field → other-context execution** (self becomes other)
- **Info leak (API key/token in JS) → live API access → cross-tenant data** (grep becomes P1)

### Escalation ladder by class (aim up, don't stop low)
| You found | Climb to |
|---|---|
| Reflected XSS | stored context → session actions (email/password change) → ATO |
| IDOR read | write variant → state change → account takeover |
| SSRF (callback only) | internal resource → metadata endpoint → credential use |
| Open redirect | OAuth flow → token theft |
| Upload accepted | serving behavior → content-type confusion → stored XSS |
| Info disclosure | credential validity → authenticated surface → tenant boundary |

Chained final impact gets scored as the CHAIN's impact (the multiplier), with each component cross-referenced. Park half-chains — never submit "could chain".

---

## B. SIGNED / ANTI-BOT-PROTECTED REQUESTS

When replay of a captured request fails because it carries a client-computed field (`sign=`, `hmac=`, `token=`, `nonce=`, `X-Sensor`), do NOT reach for the deobfuscator first. **Packet-first:**

1. **Prove replay fails** — resend the exact captured request (via `editRequest`, zero modification). If it 200s, there's no protection: keep replaying, never reverse.
2. **Check time-window fields** — many "signatures" are timestamp+nonce schemes where replay works for minutes. Re-capture fresh and replay fast.
3. **Check per-session vs per-request schemes** — if the token comes from an earlier API call (visible in your captures), replay THAT call first via `editRequest` to mint a fresh token, then use it.
4. Only if 1–3 fail: locate the signer in the JS (trace backward from the field name in the bundle slices), isolate which inputs are user-mutable vs constants, and reproduce the signature in a local script — then replay through Caido with your computed field. This stays compliant: you're reproducing the app's own client behavior, not attacking the server.
5. If the scheme is heavyweight (JSVMP/wasm), park it — burn is real, payout is rare.

---

## C. GRAPHQL DEPTH

1. **Quick kill:** introspection disabled + no visible operations → park unless the app leaks operations elsewhere (source-mapped JS).
2. **Introspection open:** dump the schema (1 request), query ONLY your own objects first — the class that pays is authz, not schema-reading (introspection alone is usually excluded).
3. **Node/relay pattern:** global object IDs → BOLA: fetch your second account's node id from its own session, then request it from account A.
4. **Keyword filters:** `newline injection` (`inte\nrospection`) and fragment tricks bypass naive blocks — one probe each, then respect the result.
5. **Never:** depth bombs / batching abuse — DoS-adjacent, excluded almost everywhere, and rate caps forbid them anyway.

---

## D. CI/CD (when repos/pipelines are in scope)

Some programs include public repos or infrastructure. If so:
1. Enumerate `.github/workflows/` — look for `${{ github.event.* }}` interpolated into `run:` (command injection via PR title/branch name — the most-paid CI/CD bug).
2. `pull_request_target` + checkout of PR head = the dangerous combo.
3. Secrets in workflow env visible to forked PRs.
4. Self-hosted runners = code execution on their infra; treat as critical.
5. Only test with a fork/PR on repos the program explicitly covers — CI/CD injection probes create artifacts; log them in the disclosure ledger and clean up branches.

---

## E. CLOUD POST-ACCESS (when SSRF/credentials land you a foothold)

**Authorization first: you may be holding live credentials — the compliant move is PROVE, not PILLAGE.**

1. Identify what you hold (token type, account, scope) — one identity call.
2. AWS: try the metadata endpoint pattern via the SSRF (`169.254.169.254`, IMDSv2 needs the token dance); if creds land, enumerate *permissions* (one `sts get-caller-identity`), demonstrate ONE sensitive read, stop.
3. GCP: metadata → service-account token → one identity/permissions call.
4. Azure: managed identity endpoint → one enumeration.
5. Storage: prove the bucket/object is readable/writable with one file (labeled, disclosed) — never exfil contents.
6. Report line: identity → permissions → the one demonstrated action → blast radius as counts, not dumps.

---

## F. PAYOUT-PRIORITY ROUTING (where the next hour goes)

Ranked by historical payout-per-hour across platforms:

1. Cross-account data access on authenticated APIs (IDOR/BOLA) — the P1/P2 factory.
2. Chains that end in ATO or RCE.
3. Stored XSS in high-trust origins (main site, admin views, email rendering).
4. Business logic in money/state flows (payments, subscriptions, cancellations).
5. Access control on second-tier services (notifications, flags, chat, vouchers).
6. SSRF with internal reach.
7. Uploads with proven serving bugs.
8. Cache poisoning with auth variance.
9. Everything reflection-encoding-shaped (mostly kills, fast to clear).

When multiple surfaces are open at once, spend the next hour on the highest row you can legally touch at your current aggression level. Say the routing choice out loud before spending.

---

## G. RECON TOOL BRIDGES (when the rig allows standalone tools)

For programs whose RoE permit scanners/automation (the "Automated tooling" line says so or is absent — default polite anyway):

- Passive sources cost nothing: `crt.sh`, Chaos API, `subfinder` passive — run freely, resolve with `dig`, feed the war board.
- Active tools (nuclei, katana, ffuf) only at the program cap (`-rate 1`-ish), only against in-scope hosts, and through the Caido proxy where possible so the traffic is captured with everything else (`HTTP_PROXY=https://127.0.0.1:8080`-style routing or tool-native proxy flags).
- Tool output is a lead source, never a finding — every nuclei hit gets a manual replay probe through the rig before it touches the board as anything but "new lead".
- Programs that say "please do not use automatic scanners" get ZERO tool traffic regardless of convenience — the constitution wins.
