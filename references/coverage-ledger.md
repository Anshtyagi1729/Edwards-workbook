# The Coverage Ledger — the War Board, Machine-Checkable

The war board is Edwards' memory: the session's coverage ledger, the report's appendix, and the resume state. The difference between a session that compounds and a session that repeats itself — now enforced by *queries*, not claims. Grafted from johnwick's coverage-ledger discipline, adapted to Edwards' compliance posture (which trims breadth by the aggression dial — coverage is dial-relative, never zero-skip unless the user opts in).

**A phase is done when a fresh ledger query says so — never when the agent says so.**

---

## The files

```
bb/<program>/
  session.conf        # compliance contract + disclosure ledger (compliance.md)
  coverage.jsonl      # one row per surface — the source of truth for "tested"
  audit.jsonl         # every outbound request: host, verdict, count (scope + rate evidence)
```

## coverage.jsonl row schema

```json
{"surface":"api.example.com /v1/invoices","type":"api",
 "in_scope":true,"tier":"3",
 "aggression":"standard",
 "recon":"untested","js_read":"untested","captured":"untested",
 "hunted":[],
 "probes":0,"request_ids":[],
 "status":"untested","verdict":"","evidence":"","revive_if":""}
```

- `hunted[]` accumulates classes actually run: `idor`, `logic`, `xss`, `dom-xss`, `second-tier`, `api-arch`, `uploads`, `sqli`, `ssti`, `xxe`, `smuggling`, `cache`, `race`, `auth-ato`, `graphql`, `cors`, `redirect`, `host-header`, `takeover`, `debug-info`, `csrf`, `mfa`, `ws`, `403-bypass`.
- `status` ∈ `untested | open | parked | killed | HIT`. `HIT` freezes the surface → VALIDATE.
- `revive_if` is mandatory on every `parked` row (what would make it worth reopening).
- A surface with zero rows has NOT been tested. "Looks clean" without a row is a process failure.

## Init (SETUP, right after scope lock)

```bash
# enroll every in-scope asset as an untested row
while read a; do
  jq -cn --arg a "$a" '{surface:$a,type:"host",in_scope:true,tier:"",aggression:"standard",
    recon:"untested",js_read:"untested",captured:"untested",hunted:[],probes:0,request_ids:[],
    status:"untested",verdict:"",evidence:"",revive_if:""}' >> bb/<program>/coverage.jsonl
done < <(awk '{print $1}' IN_SCOPE_LIST)
```

## The audit log (audit.jsonl)

One line per outbound request — the scope-guard's evidence trail and the rate-cap's counter:

```json
{"ts":"2026-12-06T14:22:03Z","host":"api.example.com","url":"/v1/invoices/123","method":"GET",
 "via":"editRequest","scope":"in","cap_ok":true}
```

Every send appends here. `scope:"out"` must never appear; if it does, STOP the session and re-run the scope verification (setup.md §3). The cap check counts today's lines within the sliding window before the next send.

## The queries (run at every mode switch — evidence before claims)

```bash
# What is still untested? (must be empty before HUNT ends)
jq -c 'select(.in_scope and .status=="untested")' coverage.jsonl

# Recon phase incomplete:
jq -c 'select(.in_scope and .recon!="done")' coverage.jsonl

# JS not read (custom bundles) on a JS-heavy surface:
jq -c 'select(.in_scope and .js_read!="done" and .type!="host")' coverage.jsonl

# Hunt incomplete for the current dial (classes the surface exposes but hunted[] lacks):
#   compare .hunted[] against the surface's exposed-class list you wrote at recon

# Whole-run invariant (must print 0):
jq -s '[.[]|select(.in_scope and .status=="untested")]|length' coverage.jsonl

# Rate evidence for the last hour (cap proof for the report):
jq -s '[.[]|select(.ts > "2026-12-06T13:22:00Z")]|length' audit.jsonl
```

## Phase gates (per mode)

| Leaving mode | Gate evidence required before advancing |
|---|---|
| SETUP | scope checks pass (in=true/out=false ×2) · tamper dry-run clean · session.conf + coverage.jsonl exist |
| RECON | `recon!="done"` query returns no rows for the current dial's surface list |
| CAPTURE | endpoint map + ID atlas written for every captured surface (`captured:"done"`) |
| HUNT | untested-query prints 0 **within the dial's declared breadth**; every parked row has `revive_if` |
| VALIDATE | every candidate has a recorded gate verdict (validation.md) in `findings/` |
| REPORT | ledger repeated in every submission; teardown logged |
| PARK | board final state + rig state + first-10-minutes written (reporting.md) |

Running a gate and declaring the phase done without *showing* the empty query output is a gate violation. If rows return, name them, finish them, re-run.

## Discipline (unchanged from the prose board — now with teeth)

- Every probe lands on the board; every kill carries evidence; every park carries `revive_if`.
- Every HIT freezes its surface immediately → VALIDATE; no probing around a confirmed finding.
- Update the board at every state change; restate the aggression dial at the top of each exchange.
- Delegated sibling work lands here too: a sibling run that produced no board rows did not happen.
- A finding without a board entry is an orphan; a kill without evidence will be re-tested and burn next session's budget.
