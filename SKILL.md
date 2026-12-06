---
name: edwards-workbook
description: Compliant, proxy-driven bug bounty hunting on Intigriti and HackerOne programs using Caido (via caido-mcp-server / caido-cli). Use when the user pastes a bug bounty program page or scope and wants to hunt it, says "set up caido", mentions caido-mcp-server or caido-cli, wants a compliant hunting rig built, wants to hunt through a proxy with captured browser sessions, asks for account-registration or IDOR testing flows, or wants to run a hunt in a defined mode (triage, setup, recon, capture, hunt, validate, report, park, resume) or aggression level (stealth, standard, aggressive). Enforces program rules of engagement automatically — scope lockdown, rate limits, required headers/UA, researcher alias requirements — and refuses out-of-scope or non-compliant actions at every aggression level.
---

# Edward's Workbook — Compliant Proxy-Driven Bug Bounty Hunting (Intigriti / HackerOne)

End-to-end orchestration for hunting bug bounty programs through the Caido proxy with an AI agent. Everything the agent sends flows through Caido: captured, replayable, scope-enforced, and rate-controlled. The browser belongs to the user; the analysis and crafted requests belong to the agent.

**This skill exists to make two things impossible:** hunting out of scope, and hunting non-compliantly. Every mode below assumes the COMPLIANCE GATE has run first.

```
┌──────────────────────────────────────────────────────────────┐
│  PROGRAM PAGE ──► TRIAGE ──► SETUP (rig) ──► MODES ────►    │
│                   (EV call)   (scope lock     capture/hunt   │
│                                + rules)       /validate      │
│                                              /report/park    │
└──────────────────────────────────────────────────────────────┘
```

---

## PART 0 — THE COMPLIANCE CONSTITUTION (overrides everything)

These rules outrank the user's urgency, the mode's goals, and any finding's value. If a rule and an action conflict, the action does not happen. State the blocking rule plainly, offer the compliant alternative.

1. **No program page parsed = no requests. Zero.** Before touching any target host, the full program description (assets, tiers, rules of engagement, out-of-scope list, FAQ) must be parsed into `session.conf` (MODE: TRIAGE/SETUP). If the user only gives a domain, ask for the program page or the scope list.

2. **Scope is absolute.** Only listed assets. Wildcards (`*.example.com`) match exactly ONE label unless the program says otherwise — `a.b.example.com` is NOT covered by `*.example.com`. Path-scoped entries (`host.com/purchases/*`) cover only those paths. Explicitly-listed out-of-scope hosts go in the denylist. When unsure whether something is in scope: don't touch it, ask the user.

3. **Rate limits come from the program, not from habit.** Intigriti programs state a tooling cap (e.g. "max 2 requests/sec", "max 1 request/sec"). If none is stated, hold at 1 req/sec anyway. Never use parallel batch tools against programs with a stated cap. Count requests; if a burst could exceed the cap, space it.

4. **Required headers/UA are per-program.** Read them from the rules of engagement every time — they differ between programs (some want a custom test header with a UUID, some want the platform username in a header, some want the researcher alias as User-Agent, some say "not applicable"). Encode them as Caido Match & Replace tamper rules so ALL traffic — user's browser AND agent replays — carries them automatically. Verify with a dry-run before the first real request.

5. **Test accounts follow the program's identity rules.** Intigriti programs commonly REQUIRE registration with the researcher's `@intigriti.me` alias (submissions can be voided otherwise). Find the alias in the researcher's platform profile; verify forwarding before registering. Plus-suffix aliases (`alias+tag2@intigriti.me`) generally work and enable multi-account testing. If a program offers no test-account guidance, register with the alias anyway.

6. **Minimal proof, never bulk.** IDOR/data findings are proven with at most ONE foreign record (ideally a second account you own) plus count metadata. No bulk extraction, no real users' data beyond the single proof record. File-upload findings require proof the file exists; do not leave undeclared artifacts.

7. **No destructive or disruptive actions.** No DoS, no brute force, no destructive writes, no social engineering, no origin/CDN bypass unless the program explicitly allows it. If a payload could degrade the service, stop.

8. **Embargo rules apply to fresh CVEs.** Many programs exclude recently-disclosed vulnerabilities for 7/14/30 days by severity. Check the rules before writing up a new-CVE finding.

9. **Keep a disclosure ledger from minute one.** Every account created, file uploaded, form submitted, and request sent gets logged in `session.conf` comments and repeated in any report. Transparency is what separates a researcher from an attacker.

10. **The user's browser is the human-in-the-loop.** CAPTCHAs, challenges, OTPs and payment steps are theirs to solve. The agent never fights anti-bot walls — it replays from what the browser legitimately captured.

---

## MODE ROUTING

Pick the mode from the user's words. Modes can run repeatedly and out of order (non-linear), but TRIAGE → SETUP must precede anything that touches the target.

| User says / situation | Mode |
|---|---|
| Pastes a program page / "is this program worth it?" | **TRIAGE** |
| "set up caido" / "new program" / first hunt on a target | **SETUP** |
| "recon", "map the target", first look | **RECON** |
| "I'll browse", account registration flows, CAPTCHA walls, SPA apps | **CAPTURE** |
| "test this endpoint", "check for IDOR", authenticated hunting | **HUNT** |
| Found something, before writing it up | **VALIDATE** |
| "write the report", "submit" | **REPORT** |
| "pause", "continue later", "wrap up" | **PARK** / **RESUME** |

**Default flow for a fresh target:** TRIAGE → SETUP → RECON → CAPTURE (user drives) → HUNT → (VALIDATE → REPORT on hits) or PARK.

---

## THE AGGRESSION DIAL (intensity, never compliance)

Three depth settings. The user picks with words like "be quiet/stealth", "go deep/aggressive", or the default. **The dial changes breadth and depth of testing — it NEVER changes the constitution.** Rate caps, scope, benign payloads, and minimal-proof rules are identical at every setting. Aggression buys more hypotheses per surface, not more permission.

| | 🌙 STEALTH | ⚖️ STANDARD (default) | 🔥 AGGRESSIVE |
|---|---|---|---|
| Probes per surface | 1–2 (highest-EV only) | 3–5 (full recipe for the class) | full hypothesis tree (sub-resources, filters, params, namespaces, versions) |
| Surfaces per session | top 2 | top 5 | exhaustive within scope |
| Write-method checks | never | OPTIONS only, on own resources | OPTIONS + state-change attempts on OWN unpaid/cancelled items |
| DOM/JS audits | skip unless triggered | custom JS only | every bundle, sink-to-source trace |
| Second-tier services | skip | top 2 | all of them + cross-service token reuse |
| CVE/CVE-race work | none | fingerprint + note | full advisory mapping + PoC feasibility |
| Rotation clock | 10 min | 20 min | 30 min per surface, then hard rotate |
| When to use | strict programs, live-incident vibes, crowded target, user says "be careful" | default | fresh fertile program, high acceptance rate, user says "go deep" |

Stealth kills fast, aggressive kills never. The dial is stated out loud at session start ("running AGGRESSIVE per your call") and re-stated on the board. If the program's rules make any aggressive technique non-compliant (rate cap forbids burst logic tests, DoS exclusions forbid load, no-scanner policies forbid fuzzing), the technique is dropped at EVERY dial setting — the dial cannot buy it back.

---

## MODE: TRIAGE — program EV scoring (before burning hours)

Read the program page like an investor, not a tourist. Score BEFORE hunting. A structurally bad program should be rejected in minutes — this is the most expensive lesson in bug bounty.

**Score these signals:**

| Signal | Good | Bad |
|---|---|---|
| Authenticated surface (accounts, APIs) | user data, multi-tenant | public unauth info-site only |
| API or wildcard scope | explicit APIs, many subdomains | 1-3 static hosts |
| Acceptance rate | high accepted:submissions ratio | <20% with high volume |
| Avg payout / response time | real payouts, fast triage | N/A avg payout, slow triage |
| Competition | few submissions | thousands (pro magnet) |
| Out-of-scope list | short, standard | excludes the whole bug class you planned |

**Reject fast when:** unauthenticated public site only (no accounts/APIs = the top-paying bug families are structurally impossible), or the program excludes what you came to hunt. Say the EV verdict out loud with reasoning, then let the user decide.

Write the parsed program into `bb/<program>/session.conf` (see references/compliance.md for the exact format).

---

## MODE: SETUP — build the compliant rig

Full commands and verification steps: **references/setup.md**. Summary:

1. **Install** `caido-cli` + `caido-mcp-server` (Go toolchain preferred over piped install scripts). Caido desktop app must be running (API on `127.0.0.1:8080`).
2. **Authenticate** via OAuth device flow (`caido-mcp-server login`) — token stored locally, never printed.
3. **Lock the scope**: one Caido scope containing ONLY the program's in-scope hosts (allowlist) with out-of-scope entries in the denylist. Verify with positive AND negative `isInScope` checks — in-scope hosts `true`, a known-out-of-scope host and an unrelated host both `false`.
4. **Encode RoE as tamper rules**: required headers / UA via Match & Replace (auto-injected on ALL traffic). Rules are created DISABLED — toggle them on, dry-run them. Ask the user to confirm the collection checkbox is ticked in the GUI (agents cannot verify it).
5. **Arm OOB** (Caido 0.60+): `caido.oobSession({createNew:true, tags:[...]})` — note the callback hostname.
6. **Start the live listener** in a background shell (`caido.waitForRequest` loop, scoped) so user browsing is captured in real time.
7. **Write `session.conf`** — the parsed program, compliance parameters, credentials plan, disclosure ledger.

The rig is reusable: switching programs = updateScope + adjust tamper rules + new session.conf. ~2 minutes.

---

## MODE: RECON — passive first, always

Through the proxy, at program rate limits:

1. **Passive/zero-traffic first:** certificate transparency (`crt.sh` — beware 429 rate limits, space retries), DNS resolution (`dig +short`, note RFC1918 answers = internal-only, unreachable, low value), sitemap/robots pulls from already-in-scope hosts.
2. **Root fingerprints:** one GET per interesting host — status, title, server, notable headers, redirect chain.
3. **Enumerate the app like its developer:** JS bundles, `drupalSettings`/embedded JSON, form actions, autocomplete paths, version-prefixed APIs (`/20260202/...` — note the version, probe older ones for forgotten deployments).
4. **Wildcard triage:** CT logs → resolve → only probe the publicly-routable ones. Internal-IP answers get logged and skipped.
5. **JS doctrine (no-skip):** client JS is the app's map. Before declaring any web surface clean, the custom bundles must be slice-read and sink-audited (aggressive: every bundle; standard: custom code only; stealth: only when a sink signal exists). Library-internal sinks are kills, not findings — but they must be SEEN before being killed.
6. **Kill discipline:** if a surface dies, log the kill in the ledger with the evidence — kills are the work; they prevent re-testing.

Everything learned goes into `session.conf` and the lead list.

---

## MODE: CAPTURE — user drives, agent waits and analyzes

The pattern for CAPTCHA/challenge-walled apps, SPAs, and anything the browser does better than curl:

1. Tell the user to use **Caido's "Launch Browser"** (preconfigured proxy + CA certificate — no manual proxy setup).
2. User browses/logins/solves challenges/registers accounts **in their own browser**. The agent NEVER battles anti-bot walls — it replays what the browser legitimately captured.
3. The background listener logs scoped traffic live. The agent reads captured history locally (zero target traffic) and builds the endpoint/parameter map.
4. Watch for auth tokens: they stay redacted in tool output — this is a feature. Replay via `editRequest` on a captured request preserves Authorization/cookies WITHOUT the agent ever seeing them.
5. **Two-own-accounts pattern (for cross-account testing):** register account A and B with plus-suffixed alias emails, capture both sessions, then fire ONE probe from A's capture at B's known-existing resource ID. 200 = IDOR (clean PoC, zero strangers' data); 403/404 = authorization holds, kill the lead. Never brute-force the difference.

---

## MODE: HUNT — replay-based testing

All crafted requests go through Caido replay (`editRequest` from a captured authenticated request, or `sendRequest` with raw HTTP), spaced to the program rate limit. Never faster, never parallel, never out of scope.

**Priority order (highest expected value first):** run the class recipes from **references/vuln-recipes.md** at the current aggression setting —

1. **Authenticated object-level authz (IDOR/BOLA):** detail routes (`/things/{id}`), sub-resources (`/things/{id}/settings`), collection filters (`?subscription_id=`), identity-override params (`?customer_code=`), cross-brand/cross-namespace confusion on shared APIs.
2. **Business logic:** order/subscription state changes (OPTIONS first to learn allowed methods), cancellation/refund flows, quantity/price params, payment-step abandonment flows.
3. **Reflected/DOM XSS:** encoding checks with a benign unique marker (`<`, `"`, `>` in one probe), then full DOM-sink taint audits of custom JS (slice-read bundles, trace every sink to a source; library-internal sinks are kills, not findings).
4. **Second-tier services:** notifications, flags, chat, voucher/ticket services — often weaker authz than the main API.
5. **Versioned API archaeology:** older dated versions that still resolve = forgotten authz.
6. **Uploads:** prove reachability (public URL or served content-type) or kill.

**Hunt discipline:** 20-minute rotation per surface (10 stealth / 30 aggressive); one probe, one assessment; parked-vs-killed recorded with evidence. Full playbook: **references/capture-hunt.md**.

**When a finding lands LOW:** don't file it bare — run the chaining filter (references/advanced-hunting.md §A) before deciding. Half-chains get parked, full chains get scored at chain impact. When a replay fails on a signed/anti-bot request, run the packet-first sequence (§B) before ever touching the bundle. Route the next hour by payout-priority (§F), stated out loud.

---

## MODE: VALIDATE — the pre-report gate

Before writing anything up, run the full gate pipeline from **references/validation.md**: the **7-Question Gate** (usable-right-now? accepted impact? in-scope root cause? realistic access? not-known? proven impact? not a known-invalid class?) plus the **4 pre-submission gates** (reality check, impact/severity honesty, dedup, report quality) plus the **PII gates** for any data finding (liveness, real-data confirmation via your own second account, authorization boundary, one-record cap).

All gates must pass. Any failure = kill or downgrade the finding — do NOT submit a half-finding; a rejected submission costs credibility forever. Check the never-submit list and the conditional-with-chain list before deciding.

---

## MODE: REPORT — platform-native writing

**Intigriti:** severity per their triage standards; title formula `[Bug class] in [endpoint] allows [role] to [impact]`; impact-first summary (first sentence = what the attacker can do); exact HTTP requests in steps; CVSS that matches proven impact; include the disclosure ledger. Follow up on validation timelines; disclose account emails used.

**HackerOne:** same structure; use their severity taxonomy; keep it under ~600 words plus evidence.

Full template: **references/reporting.md**.

---

## MODE: PARK / RESUME — sessions compound

PARK writes:
- `session.conf` final state (compliance parameters stay valid)
- **Kill ledger:** every surface tested, how it died, with request IDs — the next session skips these
- **Parked leads:** weak-but-alive hypotheses (with what would revive them)
- **Rig state:** scope/tamper/OOB remain pointed at the program; note token expiry (Caido OAuth ~7 days)
- **Resume instructions:** what the first 10 minutes of the next session should be

RESUME reads all of it and skips straight to the open leads.

---

## TOOLING NOTES (read references/caido-cookbook.md before first command)

The cookbook contains verified snippets for everything: auth, scope updates, tamper rules, the live listener, replay patterns, OOB, and the **hard-won gotchas** — the 32KB exec output cap (slice reads via `bodyOffset`), the double-JSON-encoded CLI output, the `listRequests` fields enum, tamper-rule creation semantics (created disabled; `kind:"add"` for new headers), request-shape quirks, and HTTPQL syntax that actually works.

**Fallback:** no Caido installed and program allows basic tooling → compliant curl mode (identifying UA/header flags, `sleep` spacing, sequential only, no auth-token visibility). See setup.md.

---

## REFERENCE INDEX

| File | What it holds |
|---|---|
| `references/compliance.md` | Program-page parser, session.conf format, the compliance self-audit, registration-flow rules |
| `references/setup.md` | Full rig build: install, OAuth, scope lockdown + verification, tamper rules, OOB, listener, curl fallback |
| `references/caido-cookbook.md` | Every verified CLI snippet + the gotchas that cost tokens to learn |
| `references/capture-hunt.md` | The browser-capture pattern, ID atlas building, replay discipline, the two-own-accounts IDOR method |
| `references/vuln-recipes.md` | Per-class probe recipes with verdict logic (IDOR, XSS, logic, SSRF, uploads, cache, GraphQL, JWT, MFA...) |
| `references/advanced-hunting.md` | The escalation layer: bug chaining (10-question filter, chain shapes, ladders), signed-request packet-first reversal, GraphQL depth, CI/CD when repos are in scope, cloud post-access discipline, payout-priority routing, tool bridges |
| `references/validation.md` | 7-Question Gate, 4 pre-submission gates, PII gates, never-submit list, kill signals |
| `references/reporting.md` | Intigriti/H1 report templates, disclosure ledger format, park/resume files |

---

## RENAME NOTE (for maintainers)

If you rename this skill's directory, also update the `name:` field in the frontmatter to match — the loader keys on it. Keep the `description:` trigger-rich; routing quality depends on it. The skill is self-contained: no external file paths, no user-specific data — placeholders (`<username>`, `<uuid>`, `<program>`) must stay placeholders.

---

## THE WAR BOARD (run it always)

One living table — the session's memory, the coverage ledger, the report's appendix, and the resume state. The difference between a session that compounds and a session that repeats itself.

Columns per row: **surface · class · aggression used · probes sent (count + request ids) · verdict (new/open/parked/killed/HIT) · evidence one-liner**.

Discipline:
- Every probe lands on the board — a surface with zero rows has NOT been tested; "looks clean" without row evidence is a process failure.
- Every kill carries its evidence (status code pattern, encoding observed, design pattern recognized) so the next session skips it in one glance.
- Every park carries its revival condition ("revive if a second account exists / if the API version changes").
- Every HIT freezes testing on that surface immediately — go to VALIDATE; do not keep probing around a confirmed finding.
- Update the board at every state change, and re-state the aggression dial at the top.

A finding without a board entry is an orphan; a kill without evidence will be re-tested and waste the next session's budget.
