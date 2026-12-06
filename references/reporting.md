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
