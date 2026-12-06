# Reporting — Platform-Native Submissions, Disclosure, Park & Resume

## The most important rule

The report's first sentence states what the attacker CAN do — not what you found. Impact first, always. Triagers read hundreds of reports; the ones that get paid lead with harm.

---

## Intigriti template

```markdown
## Summary
<One sentence: attacker (role) can <concrete harm> via <endpoint/feature>, resulting in <business consequence>.

## Affected asset
<host/path> (tier <N>)

## Steps to reproduce
1. <exact step — every request shown as: METHOD /path (with the compliant headers noted)>
2. ...
3. <the response that proves it — one record, your own second account where possible>

## Impact
<What a real attacker gains. Tie to the program's own worst-case list if it matches
("this is your stated worst-case: obtaining sensitive user data").>

## Severity
<CVSS 3.1 vector + score that MATCHES the proven impact — never the theoretical maximum.>
<Note the platform's severity bands if the program publishes them.>

## Disclosure of research actions
<The session's disclosure ledger: accounts registered (with alias emails), benign
artifacts uploaded, forms submitted, total request volume. This is what separates a
researcher from an attacker — put it in writing before they ask.>
```

## HackerOne template

Same skeleton (Summary / Affected asset / Steps / Impact / Severity / Disclosure), plus:
- Use H1's severity taxonomy; weakness CWE reference if obvious.
- Supporting materials section: request/response pairs, screenshots with the alias account visible.
- If the finding is medium+, state the attack prerequisites honestly (authenticated? requires victim action?) — H1 triagers downgrade "silent prerequisites".

## Bugcrowd template

Same skeleton, plus the VRT and severity-request mechanics:

1. **VRT category** — pick the highest-severity node that still accurately describes the bug. Search order: primary class (`IDOR`, `XSS`, `auth bypass`) → data category (`PII`, `disclosure of secrets`) → control bypassed (`broken access control`) → endpoint type (`no rate limiting on form > login`) → generic parent (`Server Security Misconfiguration > Other`). No good node exists → closest `Other` + a one-line "VRT mapping note" leading the body.
2. **Severity request paragraph — FIRST in the body** when the VRT default underrates proven impact:
   ```markdown
   ## Severity request — please review carefully before applying VRT default
   The closest VRT category is "<node>", which defaults to P[N]. I am requesting evaluation
   at P[M] (standalone | in chain with submission <UUID>) because: 1. <impact axis>…
   ```
   Never over-claim P1; reserve it for ATO-without-interaction / RCE / mass-PII / fund theft.
3. **OOS-clause pre-emption** — if a clause *might* be cited against you, include an "In-scope justification" section that quotes it and shows why it doesn't apply (e.g. the rate-limit exclusion covers *non-authentication* endpoints; yours is an auth primitive).
4. **Chained findings** — file the primitives first (each at standalone severity), then the chain consumer with real submission UUIDs, then edit each primitive to backfill the consumer's UUID. Cross-reference, never merge bounties.

## Title formula

`[Bug class] in [endpoint/feature] allows [role] to [impact]`
Good: "IDOR in /api/v1/invoices/{id} allows any authenticated user to read other customers' invoices"
Bad: "Security issue on your website"

## Severity honesty

- CVSS matches PROVEN impact, not theoretical maximum. Padding severity is the fastest way to get downgraded and remembered.
- Data finding with one record shown + counts stated = the honest scale. Never imply mass without showing the capability exists.
- Chained findings: score the chain's final impact, note the multiplier logic explicitly, and cross-reference each component submission if filed separately.

## Persistence rule

Rejected or downgraded? Read the triager's reason, respond ONCE with either a corrected PoC or a polite, evidence-based rebuttal — never a re-submission of the same thing. If the program's platform has a severity-appeal convention, use it; otherwise accept and log. Angry re-submits get researchers banned.

## Submission order (multi-finding sessions)

1. Chain primitives before their consumer (UUIDs don't exist until filed).
2. Best-evidenced standalone findings next — a clean P3 establishes credibility before anything OOS-adjacent.
3. Risky findings last; by then your track record on the engagement is doing work for them.
4. Never batch-file everything within minutes (reads as spam); keep a running `submissions.txt` (UUID · severity · one-liner) — triager conversations reference it.

## Researcher hygiene & teardown (before PARK, every session)

- **Account-state restoration:** after any state-change PoC (password/email/phone change, device removal), restore the account immediately and document the restoration — or document honestly why it's impossible (a sent email can't be unsent).
- **Credential rotation:** after submitting any report whose evidence shows a session cookie or password, rotate the session (re-login) and the test-account password. Anything visible in screenshots is dead by the time a triager reads it.
- **Artifact cleanup:** where the program asks, delete uploaded test files and close the flows you opened; note every deletion in the ledger ("disclosed and cleaned"). Undeclared artifacts are constitution rule 6 violations.
- **Locked account:** never create a second account to bypass a lock — contact the program with your platform username and the report ID and wait.
- **The ledger rides along:** the DISCLOSURE_LEDGER block from session.conf is repeated in every report's disclosure section. This is what separates a researcher from an attacker.

## Platform-specific tactics worth knowing

- **VRT/category fallbacks:** if the taxonomy has no exact match, search for the closest category and say why in the body.
- **OOS rebuttals:** if a triager cites an out-of-scope clause, rebut only with evidence that the clause doesn't apply (e.g. "the exclusion is rate-limit *bypass*; this finding is the missing authz itself").
- **Known-issues respect:** before submitting, re-check the program's known/accepted list — duplicates burn goodwill.

## Disclosure ledger format (kept in session.conf, repeated in every report)

```
DISCLOSURE_LEDGER=(
  "DATE registered alias+tag1@platform.me on <host> (registration flow abandoned at payment)"
  "DATE uploaded benign file <name> (fid if known) to <form>"
  "DATE submitted webform on <path> with dummy data (1 submission, disclosed)"
  "DATE total request volume to target: ~N across the session, max rate <cap>"
)
```

## PARK file format (per program)

```
bb/<program>/
  session.conf        # compliance contract + ledger (stays valid)
  park.md             # resume state:
                      #   - war board final state (all rows)
                      #   - open leads: surface + next probe + what's needed to run it
                      #   - parked leads + revival conditions
                      #   - kills with evidence (so next session skips them)
                      #   - rig state: scope/tamper/OOB still pointed at program,
                      #     token expiry date, listener status
                      #   - first-10-minutes instructions for RESUME
```

## RESUME protocol

Read session.conf → park.md → verify rig (scope checks, tamper dry-run, token status) → go straight to the open leads. Never re-run killed surfaces; never re-triage the program unless its page changed ("View changes" markers on the platform listing).
