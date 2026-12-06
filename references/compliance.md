# Compliance — Parsing a Program Page into session.conf

The program page is a contract. This reference turns it into a machine-readable compliance file that the agent treats as law for the whole session.

## What to extract (in order)

### 1. Assets & tiers
- Every in-scope asset with its type (URL / Wildcard / IP Range) and tier.
- **Wildcard semantics:** `*.example.com` = exactly one label. Sub-subdomains are out unless a deeper wildcard exists. Path-scoped entries (`host/path/*`) are host+path limited. IP ranges are direct targets.
- Explicit **out-of-scope** asset entries (some programs list them in the assets section!) → denylist.
- Note tiers: findings on a low tier pay less; report the tier with the finding.

### 2. Rules of engagement
- **Rate limit** ("max N requests/sec", "max RPS") → hard cap. Default 1/sec if unstated.
- **Required request header** (name + value; Intigriti programs often use a per-program test header) → tamper rule.
- **User-Agent requirement** ("Mozilla/5.0 {Username}") → UA replace rule. "Not applicable" → no rule.
- **@platform.me alias** requirement for test accounts → registration gate.
- **Automated tooling** policy → governs scanner use; when "Not applicable", stay polite anyway.

### 3. Out-of-scope / exclusions list
Read it line by line and write it into the file verbatim-ish. Common entries and what they mean for hunting:
- "Pre-Auth Account takeover/OAuth squatting" → don't hunt OAuth ATO pre-auth; post-auth impersonation is still fair game.
- "Blind SSRF without proven business impact (pingbacks insufficient)" → OOB callback alone ≠ report.
- "Arbitrary file upload without proof of the existence of the uploaded file" → must demonstrate reachability.
- "DoS/DDoS or brute force" → no load testing, no rate-limit-bypass work.
- "Direct access to origin and bypassing CDN" → don't.
- "Submissions without PoC" → every finding needs reproduction steps.
- **Embargo windows** ("new vulnerabilities with severity X out of scope for N days") → check disclosure dates for CVE-based findings.
- **Special asks:** some programs explicitly *invite* certain research (e.g. "we would appreciate UUID enumeration reports") — these are high-EV targets; prioritize them.

### 4. FAQ / account policy
- Test credentials provided? Where to register? Dummy-address guidance? "Cancel at payment step" flows?
- Response/validation timelines (for expectation-setting).
- Payout tiers per severity (for EV triage and report severity targets).

### 5. Program stats (for TRIAGE mode)
- submissions received / accepted / avg payout / total payouts / response times. Compute acceptance rate. Recent activity (are triagers active?).

## session.conf format

```bash
# <PLATFORM> <PROGRAM> - session config (created <date>)
PROGRAM="<platform>: <program name>"
PLATFORM="intigriti|hackerone"
INTIGRITI_USERNAME="<platform username>"
ALIAS="<platform alias>"          # e.g. username@intigriti.me (+suffixes work)
RATE_LIMIT_RPS=<n>                 # from RoE; default 1
REQUIRED_HEADER_NAME="<name>"     # or NONE
REQUIRED_HEADER_VALUE="<value>"
REQUIRED_UA="<format>"            # or NONE
AUTOMATED_TOOLING="<policy>"
EMBARGO="<per-severity embargo days or NONE>"

IN_SCOPE=( ... )                  # verbatim asset list + tiers
OUT_OF_SCOPE=( ... )              # verbatim exclusions worth remembering
SPECIAL_INVITES=( ... )           # what the program explicitly asks for

DISCLOSURE_LEDGER=( )             # append every account/artifact/action:
                                  #   "2026-12-06 registered <email> on <host>"
                                  #   "2026-12-06 uploaded benign test file <name>"
                                  #   "2026-12-06 submitted webform on <path>"

LEADS=( ... )                     # new/open/parked/killed + evidence
KILLS=( ... )                     # surface, method, verdict, request ids
```

## The compliance self-audit (run at every mode switch)

Before starting any new phase, confirm:
1. Scope still matches the program (scope checks pass)?
2. Tamper rules enabled and dry-run clean?
3. This phase's requests ≤ rate cap (count them)?
4. Every planned URL host in the allowlist? Every path within path-scoped entries?
5. Any planned account action using the alias?
6. Ledger current?

If any answer is "no" or "unsure" — stop and fix before proceeding. When genuinely ambiguous (e.g. "is this subdomain covered by the wildcard?"), default to NOT touching it and ask the user to confirm against the program page.

## Registration flows (the compliant way)

- Use the platform alias for every test account. Where multi-account testing is needed, plus-suffixes (`alias+tag2@platform.me`) generally deliver to the same inbox — verify once.
- Dummy personal data only (obviously fake names, your own phone if a real contact number is required — never a stranger's).
- Programs that document an abandon-at-payment registration flow ("cancel on the payment step") mean it: complete through account creation, abandon before any charge, and log it in the ledger.
- Never submit a real human's contact form more than needed for one proof; disclose the submission in the report.
