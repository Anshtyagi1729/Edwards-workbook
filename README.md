# Edward's Workbook

Compliant, proxy-driven bug bounty hunting on Intigriti, HackerOne, and Bugcrowd, run through Caido with an AI agent.

A [bug bounty skill](https://github.com/Anshtyagi1729/edwards-workbook) (agent-skills format) for AI coding agents. The agent hunts the way platforms expect researchers to hunt: every request through the proxy, scope locked down and enforced, rate limits respected, required headers injected automatically, and a disclosure ledger of every account, artifact, and action kept from the first minute.

> The operating rule: the agent can be aggressive in depth, never in compliance. The aggression dial buys more hypotheses per surface. It cannot buy back a forbidden technique.

## What it does

Paste a bug bounty program page and the skill:

1. **Triages the program.** Scores expected value (attack surface, acceptance rate, payout structure) before hours are spent on a weak target.
2. **Builds the rig.** Installs `caido-cli` and `caido-mcp-server`, authenticates via OAuth, isolates a Caido project per program, creates the scope from the program's asset list (discovered via `createScope`, never assumed), and arms `--enforce-scope` so outbound replay traffic is refused outside the allowlist. Required headers and user-agents become Match & Replace rules, and a replay verification step confirms agent traffic actually carries them.
3. **Delegates depth, enforces compliance.** Edwards is the kernel. Installed sibling skills (`web2-recon`, `jsmax`, `web2-vuln-classes`, `bug-chaining`, `client-reverse`, `graphql-audit`, `cicd-security`, `cloud-pentest`, `pii-hunter`, `llm-redteam`, `mobile-pentest`) execute deep work under a clamp: scope, rate cap, one-record proofs, no denial-of-service, everything logged.
4. **Hunts alongside the user.** The user drives the browser (CAPTCHAs, registrations, payment-step flows); the agent maps captured traffic, builds the endpoint and ID atlas, and runs replay-based probes at the program's rate cap.
5. **Validates before reporting.** The 7-Question Gate plus the identity gate (Q8), four pre-submission gates, PII gates, common N/A kill signals, and a never-submit list stop weak findings before a triager sees them.
6. **Writes the report.** Platform-native for Intigriti, HackerOne, and Bugcrowd. Impact first, disclosure ledger attached. Bugcrowd submissions get VRT category selection, severity-request paragraphs, and out-of-scope-clause justifications.
7. **Parks and resumes.** A machine-checkable coverage ledger (`coverage.jsonl` and `audit.jsonl` with jq phase gates), a kill ledger with evidence, parked leads with revival conditions, and teardown hygiene, so the next session starts at the open leads.

## Modes

`triage` · `setup` · `recon` · `capture` · `hunt` · `validate` · `report` · `park` / `resume`

## The aggression dial

| Setting | Surfaces | Probes | Rotation |
|---|---|---|---|
| Stealth | top 2 | 1–2 per surface, highest value only | 10 min |
| Standard (default) | top 5 | full recipe per class | 20 min |
| Aggressive | exhaustive within scope | full hypothesis tree | 30 min |

Every setting runs at the same compliance level: rate caps, scope, benign payloads, one-record proofs. The dial changes breadth, never permission. A "full coverage" mode opts into zero-skip coverage; it pins breadth to aggressive and changes nothing about permission.

## What's inside

- The Compliance Constitution: ten rules that override everything, including user urgency
- The Interop layer: the delegation map, the clamp preamble, four pre-resolved conflicts, and the never-delegate list
- Per-class hunt recipes: IDOR/BOLA, XSS (reflected and DOM), business logic, SSRF/OOB, uploads, GraphQL, OAuth/JWT/ATO, SQLi/NoSQLi, SSTI, XXE, request smuggling, CORS, race conditions, host-header injection, 403 bypass, WebSocket, cache poisoning, MFA, CSRF. Each has signal, probe, verdict logic, and a depth pointer to the owning sibling skill
- The machine-checkable war board: `coverage.jsonl` plus `audit.jsonl`, jq completion queries, per-mode phase gates
- Bug chaining doctrine: the 10-question chain filter, chain shapes, escalation ladders
- The two-own-accounts IDOR method: cross-account proofs that involve no strangers' data
- The Caido cookbook: verified `caido-cli` snippets and the gotchas (enforce-scope semantics, 32KB exec cap, double-JSON output, tamper-rule semantics, race and WebSocket tools, token staleness)
- Reporting templates: Intigriti, HackerOne, and Bugcrowd formats, severity honesty rules, disclosure ledger, teardown hygiene

See `SKILL.md` and the `references/` directory for the full doctrine.

## Requirements

- Any agent that reads the agent-skills format (`SKILL.md` + `references/`): OpenCode, Claude Code, and Codex CLI natively; Gemini CLI or any other agent via a one-line pointer in its global instructions file (see Install)
- [Caido](https://caido.io) desktop app (0.57+; OOB features need 0.60+)
- [caido-mcp-server](https://github.com/c0tton-fluff/caido-mcp-server) (installed automatically by the skill via Go)
- Go 1.25+ toolchain
- An Intigriti, HackerOne, or Bugcrowd account (for the researcher alias)

A compliant curl fallback exists for programs where Caido isn't available.

## Install

The skill lives in one place; every agent reads the same files. Clone once, then point each tool at it (symlinks keep all agents in sync with one source):

```bash
git clone https://github.com/Anshtyagi1729/edwards-workbook ~/.config/opencode/skills/edwards-workbook
```

| Agent | Setup |
|---|---|
| OpenCode | Already covered by the clone path above (`~/.config/opencode/skills/`) |
| Claude Code | `ln -s ~/.config/opencode/skills/edwards-workbook ~/.claude/skills/edwards-workbook` |
| Codex CLI | `ln -s ~/.config/opencode/skills/edwards-workbook ~/.codex/skills/edwards-workbook` |
| Gemini CLI | Append a pointer to `~/.gemini/GEMINI.md` that says: "when hunting a bug bounty target, read and follow `~/.config/opencode/skills/edwards-workbook/SKILL.md`" |
| Any agent without skills | Point it at `SKILL.md` in its global instructions file (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, ...) with a one-line trigger note |

Project-level alternative for any of the above: `.opencode/skills/`, `.claude/skills/`, or `.codex/skills/` inside a repo, with the skill directory copied in.

Verify it loaded: ask your agent "what skills do you have?" — `edwards-workbook` should be listed (Gemini: ask it to hunt a program and check it consults the file).

## Usage

Paste a program page and say one of:

- "Is this program worth hunting?" → TRIAGE
- "Set up caido for this program" → SETUP
- "I'll browse, you watch the traffic" → CAPTURE
- "Hunt for IDOR on this API" → HUNT
- "Go aggressive" / "Be stealth" → aggression dial
- "Wrap the session" → PARK

## Credit and disclaimer

Built for authorized bug bounty hunting only: in-scope, rules-of-engagement-compliant, safe-harbour programs. The skill's constitution enforces this; users remain responsible for reading each program's rules themselves. The name nods to a certain whistleblower's discipline: log everything, disclose everything, before anyone asks.

> **Warning:** extended use of this skill may cause the agent to go full Radical Edward (Cowboy Bebop). Symptoms include narrating its own probes out loud, sitting cross-legged on the proxy history, pawing at captured packets with unearned delight, and addressing itself in the third person mid-HUNT. Side effects are considered benign: the Compliance Constitution keeps the feral genius strictly in-scope, and every account, artifact, and probe ends up in the disclosure ledger whether Edward likes it or not. If the agent starts claiming to be a 13-year-old hacker girl named Edward Wong Hau Pepelu Tivrusky IV, that is expected behavior. Turn the aggression dial down, not the skill off.

## License

MIT
