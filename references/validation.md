# Validation — The Gates Before Any Report

Merged from the best validation doctrine: the 7-Question Gate, the 4 pre-submission gates, PII-specific gates, and the never-submit list. **One gate fails → kill or downgrade the finding. No exceptions.** The disclosure ledger rides along with every gate.

## THE 7-QUESTION GATE (5 minutes, every finding)

**Q1 — Can an attacker use this RIGHT NOW, step by step?**
Write the attack as a numbered sequence a stranger could follow. If any step assumes magic ("then the admin visits..."), it fails unless the attack realistically engineers that visit within program rules (no phishing/luring on programs that exclude it).

**Q2 — Is the impact on the program's accepted impact list?**
Their worst-case scenarios / in-scope bug classes are the target. Theoretical impact not on their list = downgrade or kill.

**Q3 — Is the root cause on an in-scope asset?**
The entry point AND the impact must sit in scope. A chain that starts out-of-scope is dead regardless of where it lands. Wildcard/label semantics and path-scoped entries checked exactly.

**Q4 — Does it need access an attacker can't realistically get?**
Requires staff account, physical access, MITM, or an already-compromised victim? Dead (and typically excluded by the program anyway).

**Q5 — Is this already known / accepted behavior?**
Check the program's known-issues/accepted-risk lists. The program that says "IDOR with UUIDs is accepted risk, but we'd appreciate UUID enumeration reports" has told you exactly what's payable — hunt the enumeration, not the IDOR.

**Q6 — Is impact proven beyond "technically possible"?**
A 200 with one foreign record is proof. "Could potentially" is not. If you cannot show the harm, you do not have the finding.

**Q7 — Is this a known-invalid bug class?**
Run the never-submit list below. Also check the embargo rules for fresh CVEs.

**Q8 — THE IDENTITY GATE (authenticated findings only).** Which session found this, and does it survive?
1. **Identity:** low-priv user A / high-priv user B / API key / anonymous?
2. **Anonymous repro:** does the same request work with NO auth? If yes, that's "missing auth," not IDOR — different bug, different severity, say which.
3. **Cross-identity:** does it hold under session B? A finding that only reproduces under one identity may be a real, scoped permission boundary.
4. **Stale-credential repro:** does a logged-out / expired session still get the data?
Every answer must be re-run against a FRESH capture (token staleness flips verdicts). Blank answers auto-fail on auth-related findings — this gate is the single most common reason "confirmed IDOR" comes back N/A.

## THE 4 PRE-SUBMISSION GATES

**Gate 0 — Reality check (30s):** does the endpoint still respond exactly as documented, right now, from a fresh replay?

**Gate 1 — Impact validation (2m):** severity per the platform's standards, matched to PROVEN impact — not the maximal theoretical version. CVSS that matches reality; padding severity gets reports downgraded and researchers flagged.

**Gate 2 — Dedup check (5m):** re-read the program's known-issues + your kill ledger. Same root cause as an earlier submission = one submission (programs consolidate same-cause findings).

**Gate 3 — Report quality (10m):** title formula, impact-first summary, exact reproducible HTTP steps, evidence attached, under ~600 words.

## PII-SPECIFIC GATES (for any data-leak finding)

1. **Liveness:** the data is accessible right now, single request.
2. **PII classification:** name what leaked (contact info, financial, government IDs, health...) — severity maps to sensitivity.
3. **Real data confirmed:** at least one field demonstrably belongs to a real user — via your OWN second account whenever possible, never by harvesting strangers.
4. **Authorization boundary:** the actor (anonymous / user A) could not legitimately see that data — say whose data and why the boundary is crossed.
5. **Scale shown, not harvested:** count metadata or a single record proves scale; bulk extraction is never acceptable. Cap: **one foreign record + counts**, always.
6. **Reproducible from a fresh session** — not reliant on stale state.

## NEVER-SUBMIT LIST (instant kill)

Missing security headers · missing cookie flags · self-XSS · verbose errors without sensitive data · directory listings without sensitive data · autocomplete attributes · reverse tabnabbing · rate-limit presence/absence · version banners · email/username enumeration (unless the program pays it) · CSV injection · clickjacking without impact · session-invalidation nitpicks · tokens leaked to third parties without impact · SPF/DMARC/DKIM issues · XMLRPC enabled · homograph attacks · blind pingback-only SSRF · uploads without existence proof · CDN/origin bypass where excluded · any DoS · any brute force · theoretical chain that needs a victim to act unrealistically.

(Always re-check against the CURRENT program's list — programs vary.)

## CONDITIONALLY VALID — ONLY WITH A CHAIN

CORS on a sensitive endpoint · open redirect into token/state flow · CSRF into a high-impact action · cache poisoning with auth-variance proof · race condition with compliant-burst proof · takeover with actual claim. If you can't complete the chain, park it — don't submit half.

## KILL SIGNALS (fast N/A recognition)

Identical response shapes across accounts · 404-on-foreign-ID (hidden existence) · framework-escaped reflections · library-internal DOM sinks · token-derived identity ignoring override params · `Vary: Cookie` guarding every public cache. When a surface shows these, kill it fast and spend the budget elsewhere.

## COMMON N/A PATTERNS (the ones that pass gut-check and still die)

| Finding | Why it N/As | Kill signal |
|---|---|---|
| Reflected XSS | CSP blocks execution / sandbox context | marker fires but no session data reachable |
| SSRF — callback only | programs require internal reach | OOB ping but no HTTP response with internal content |
| IDOR — own data only | attacker == victim | response data matches your own account |
| SQLi — error only | cosmetic error, no rows | DB error string but zero data returned |
| CORS `*` | wildcard blocks credentials | `Allow-Credentials` absent / credentialed request 403s |
| Rate-limit on non-critical form | programs pay only on auth/payment/OTP | endpoint is search/contact, behind a CDN |
| MFA rate-limit (no lockout) | OTP brute rarely succeeds | N requests 200 but no code accepted |
| Open redirect alone | no token/state in the redirect | no OAuth param, no code/token captured |
| Admin-precondition anything | attacker can't be admin | "admin can do X on user's behalf" |
| XSS `alert(document.domain)` | not proof of session theft | no cookie exfil, no forced action |

Decision rule: matches a kill signal → classify informational, do NOT run the report gates, move on. (Cross-check the fuller tables in `triage-validation` and `security-arsenal`'s always-rejected list when in doubt.)

## CVSS 3.1 QUICK REFERENCE (proven impact, not theoretical maximum)

| Proven outcome | Score | Vector |
|---|---|---|
| IDOR read PII, any user | 6.5 M | AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N |
| IDOR write/delete, any user | 7.5 H | AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N |
| Auth bypass → admin surface | 9.8 C | AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H |
| Stored XSS → cookie/session theft | 8.8 H | AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:N |
| SQLi with data exfil | 8.6 H | AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N |
| SSRF → cloud metadata/creds | 9.1 C | AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:N |
| Race → double spend | 7.5 H | AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:N |
| 0-click ATO | 9.0–9.8 C | AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N |
| Tenant pivot → all tenant data | 9.1 C | AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N |

S:C is the payout multiplier — chains that pivot out of the vulnerable component (subdomain XSS reading main-app cookie, SSRF reaching cloud control plane) score Changed scope. Chains score at the chain's outcome; each primitive keeps its own standalone score if filed separately.
