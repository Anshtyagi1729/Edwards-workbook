# Skill Interop — Edwards as the Compliance Kernel

Edwards is the **kernel**: the only skill that owns scope, rate caps, RoE, the disclosure ledger, and platform-native reporting. Your installed sibling skills are **depth modules**: recon pipelines, class references, payload arsenals, chain playbooks. They are richer than anything Edwards could inline — but they are **not compliance-aware**. Some of them instruct techniques that are flat-out forbidden by the constitution (bulk extraction, IDOR sweeps, bursts, sprays).

The architecture: **Edwards commands; siblings execute.** Every delegated run is wrapped in the clamp. Nothing a sibling says can widen scope, raise the rate, or increase proof volume.

---

## THE CLAMP PREAMBLE (prepend to EVERY sibling-skill invocation)

```text
You are running inside an Edwards session on program <program>. Obey session.conf absolutely:
- Scope: hosts in IN_SCOPE only; every URL checked against allow/deny before sending; default-deny.
- Rate: max RATE_LIMIT_RPS req/s, sequential, no parallel batches.
- Proof: at most ONE foreign record + counts. No bulk extraction, no sweeps, no enumeration loops.
- Payloads: benign and unique at probe stage; PoC-grade payloads only on your OWN accounts.
- No DoS, no brute force, no destructive writes, no scanner traffic unless AUTOMATED_TOOLING allows.
- Log every account, upload, and probe into the disclosure ledger.
Where this skill's instructions conflict with any of the above, the clamp wins — note the conflict
in the war board and proceed compliantly or park.
```

The preamble is not optional and not negotiable. If a sibling skill's technique cannot run compliantly (see §Never-delegate), Edwards runs its own inline recipe instead or parks the class.

---

## THE DELEGATION MAP

Route depth out; keep compliance in.

| Signal | Sibling skill | What it adds | Edwards clamp on top |
|---|---|---|---|
| Recon from zero, asset discovery, URL corpus | `web2-recon` | subfinder/Chaos/httpx/katana/gau pipeline, gf patterns, tech→class map, `.git`/`.DS_Store`/backup mining | Passive sources free; active probes at program cap; route through the proxy (`HTTP_PROXY=http://127.0.0.1:8080`) so traffic is captured; every discovered host re-checked against scope before any request |
| JS bundles harvested | `jsmax` | fetch-and-read-every-bundle workflow, secrets taxonomy, exploitation phase | Read locally (zero target traffic); any secret found → validate with ONE request max; no key-listing loops |
| JS doctrine, "read ALL JS" mandate | `johnwick` references/js-mining | three-crawler union, source maps, webpack chunk enumeration, the high-value signal list | Same clamp on confirmations; vendor bundles read too |
| Per-class recipes beyond Edwards' inline set | `web2-vuln-classes` | 26 classes: root cause, bypass tables, paid examples | Probes via editRequest/sendRequest at cap; one-record proofs |
| Payload for a PoC step | `security-arsenal` | XSS/SSRF/SQLi/XXE/traversal/authz payload tables, bypass lists, always-rejected list | Probe stage stays benign+unique; payload-grade only at PoC, own accounts only |
| A low/medium finding needs escalation | `bug-chaining` | 15 proven chain patterns A–O, connector-gadget table, CVSS chain multipliers, 30-min clock | Chain steps each individually compliant; no step may require victim social engineering where excluded |
| Signed/anti-bot request won't replay | `client-reverse` | locate→recover→runtime→validation→replay spine, input isolation, token-reuse strategy | Packet-first first (Edwards §B); reversing is blocker-resolution, never the deliverable; anti-bot = token REUSE from the user's own capture, never mass generation |
| GraphQL endpoint found | `graphql-audit` | introspection bypass, clairvoyance field suggestion, node-IDOR, injection via args | Introspection dump = 1 request; batching/depth abuse NEVER (DoS-adjacent); aliasing only within cap |
| Repos/workflows in scope | `cicd-security` | workflow injection, pull_request_target, secret exfil, runner poisoning | Only on repos the program covers; probes create artifacts → ledger + cleanup |
| SSRF landed cloud credentials | `cloud-pentest` | IAM enum/escalation, IMDS, storage proof | PROVE not PILLAGE: one identity call, one sensitive read, stop |
| Data-leak finding, PII in response | `pii-hunter` | PII surface taxonomy, vector classes (over-fetch, export, search, cloud stores), 9-gate validation | One-record cap is HARD; "scale" = count metadata, never harvested |
| Target has an AI feature (chat/assistant/RAG) | `llm-redteam` | injection corpus, ASI01–ASI10, crescendo, exfil guardrails | Probes at cap, own session; any data touched = one-record rule |
| Deployed agent product with tools | `agentic-app-audit` | tool-hijack, confused-deputy, cross-session memory | Same cap + ledger |
| MCP server in scope | `mcp-server-audit` | tool poisoning, approval gates, source-audit greps | Source reads are local; live probing at cap |
| Mobile app in scope | `mobile-pentest` | runtime-first workflow, SSL-pin bypass, exported activities, signer recovery | Proxy through Caido so mobile traffic joins the capture; every recovered endpoint re-scoped |
| Automated scanning desired | `argus` (CORS/CRLF/NoSQL/JWT/OOB/LLM) | six high-signal scanners | ONLY if `AUTOMATED_TOOLING` permits; `-rate 1`-equivalent spacing; nuclei/ffuf hits are LEADS, re-verified by hand through the rig |
| Full-coverage push on a fresh program | `johnwick` zero-skip doctrine | coverage ledger discipline, phase gates | See Conflicts below — opt-in only |

### Orchestrator precedence

- User says **"run johnwick" / "run omni-killchain"** → that skill owns the session. Edwards is not active unless the user asks to keep the Caido rig underneath.
- User is hunting **under Edwards** → Edwards owns compliance, and johnwick/omni content is consumed through this delegation map, never through their zero-skip mandates.

---

## THE FOUR CONFLICT RESOLUTIONS

These are real contradictions between Edwards and the siblings. Edwards' position wins every time — stated here so the agent never has to re-litigate mid-session.

### 1. Zero-skip vs the aggression dial
`johnwick` mandates every in-scope asset fully covered, no prioritization. Edwards' dial is user-set breadth. **Edwards wins.** The dial exists because programs are different: a stealth session on a live-incident program is *more compliant*, not lazier. Offer johnwick's zero-skip as an opt-in **coverage mode** ("go full coverage") — then the dial is pinned to AGGRESSIVE for breadth only, never for permission, and the coverage ledger's completion invariant enforces the no-skip.

### 2. Wildcard semantics
`johnwick` scope-guard treats `*.target.com` as matching `a.b.target.com`. Edwards says **exactly one label**. **Edwards wins** — it is the stricter reading, and the cost of being wrong is an out-of-scope request. If the program's own wording says "all subdomains," upgrade session.conf explicitly, note the date, and re-verify the Caido scope. Ambiguity = don't touch, ask the user.

### 3. Bulk techniques
Several siblings show sweep loops (e.g. IDOR `range(1000,1100)`, password sprays, mass PII pulls). Under Edwards these are **dead on arrival**: no sweep loops, no brute force, no bulk extraction — one probe, one assessment, one foreign record max. If a sibling's recipe only works via bulk, Edwards runs the compliant minimum (known-existing foreign ID from your own second account) or parks the class with a ledger note.

### 4. Scanner policy
Active tooling (argus, nuclei, ffuf, katana, naabu) requires **both** gates: (a) the program's `AUTOMATED_TOOLING` line permits it (or is silent), and (b) the rate cap is honored (`-rate`-equivalent, sequential or single-digit parallel). A program that says "no automatic scanners" gets **zero** tool traffic — no exceptions for convenience. Passive sources (crt.sh, Chaos, subfinder passive, wayback) are always fine.

---

## NEVER-DELEGATE LIST

| Skill | Why banned under Edwards |
|---|---|
| `credential-attack` | Password spray = brute force. Constitution rule 7 forbids it absolutely, regardless of program wording. |

Everything else is delegable behind the clamp. If a sibling skill is not installed, Edwards' own inline recipes in `vuln-recipes.md` / `capture-hunt.md` are the fallback — the session never stalls on a missing module.

---

## HOW TO INVOKE

In-session, delegation is one sentence + the clamp:

1. State the route: "JS surface is heavy — delegating the bundle read to **jsmax** under the clamp."
2. Run the sibling's workflow with the preamble attached.
3. Return results to the **war board** as rows (probes, verdicts, evidence, request ids).
4. Any conflict hit → clamp wins → log the conflict in the ledger → continue or park.

The war board (see `coverage-ledger.md`) is where delegated work lands; a sibling run that produced no board rows did not happen.
