# Edward's Workbook

**Compliant, proxy-driven bug bounty hunting on Intigriti & HackerOne — through Caido, with an AI agent that refuses to break the rules.**

An [OpenCode](https://opencode.ai) skill that turns an AI coding agent into a bug bounty hunting partner that works the way platforms *want* researchers to work: every request through the proxy, scope locked down, rate limits respected, required headers auto-injected, and a full disclosure ledger of every account, artifact, and action — written before anyone asks.

> The core idea: the agent can be aggressive in *depth*, never in *compliance*. The aggression dial buys more hypotheses per surface — it can never buy back a forbidden technique.

---

## What it does

Paste a bug bounty program page (Intigriti or HackerOne) and the skill:

1. **Triages it** — scores the program's expected value (attack surface, acceptance rate, payout structure) before you burn hours on a structurally hopeless target
2. **Builds a compliant rig** — installs `caido-cli` + `caido-mcp-server`, OAuths to your local Caido, locks the scope to exactly the in-scope assets (denylist for out-of-scope hosts), and encodes the program's required headers/UA as Caido Match & Replace rules so *all* traffic — your browser's and the agent's replays — carries them automatically
3. **Hunts with you** — you drive the browser (CAPTCHAs, registrations, payment-step abandonment flows are yours); the agent maps the captured traffic, builds the endpoint/ID atlas, and runs replay-based probes at the program's rate cap
4. **Validates before reporting** — the 7-Question Gate, 4 pre-submission gates, PII gates, and a never-submit list kill weak findings before a triager ever sees them
5. **Writes the report** — platform-native (Intigriti/H1), impact-first, with the full disclosure ledger attached
6. **Parks and resumes** — kill ledger with evidence, parked leads with revival conditions, so the next session starts at the open leads, not at zero

## The modes

`triage` · `setup` · `recon` · `capture` · `hunt` · `validate` · `report` · `park` / `resume`

## The aggression dial

| 🌙 Stealth | ⚖️ Standard (default) | 🔥 Aggressive |
|---|---|---|
| top 2 surfaces, 1–2 probes each | top 5, full class recipe | exhaustive hypothesis trees |
| 10-min rotation | 20-min rotation | 30-min rotation |

Every setting runs at the same compliance level — rate caps, scope, benign payloads, one-record proofs. The dial changes breadth, never permission.

## What's inside

- **The Compliance Constitution** — 10 rules that override everything, including the user's urgency
- **Per-class hunt recipes** — IDOR/BOLA, XSS (reflected + DOM), business logic, SSRF/OOB, uploads, GraphQL, JWT, cache poisoning, MFA, CSRF... each with signal → probe → verdict logic
- **Bug chaining doctrine** — the 10-question chain filter, proven chain shapes, escalation ladders
- **The two-own-accounts IDOR method** — clean cross-account PoCs that involve zero strangers' data
- **Battle-tested Caido cookbook** — every verified `caido-cli` snippet plus the gotchas (32KB exec cap, double-JSON output, tamper-rule semantics, token staleness...)
- **Reporting templates** — Intigriti & HackerOne formats, severity honesty rules, disclosure ledger

See `SKILL.md` and the `references/` directory for the full doctrine.

## Requirements

- [OpenCode](https://opencode.ai) (any recent version with skill support)
- [Caido](https://caido.io) desktop app (0.57+; OOB features need 0.60+)
- [caido-mcp-server](https://github.com/c0tton-fluff/caido-mcp-server) (installed automatically by the skill via Go)
- Go 1.25+ toolchain
- An Intigriti / HackerOne account (for the researcher alias)

A compliant curl fallback exists for programs where Caido isn't available.

## Install

```bash
git clone https://github.com/<you>/edwards-workbook ~/.config/opencode/skills/edwards-workbook
```

(Windows: clone into `%USERPROFILE%\.config\opencode\skills\edwards-workbook`; project-level alternative: `.opencode/skills/` inside a repo.)

Verify it loaded: ask your agent *"what skills do you have?"* — `edwards-workbook` should be listed.

## Usage

Paste a program page and say one of:

- *"Is this program worth hunting?"* → TRIAGE
- *"Set up caido for this program"* → SETUP
- *"I'll browse, you watch the traffic"* → CAPTURE
- *"Hunt for IDOR on this API"* → HUNT
- *"Go aggressive"* / *"Be stealth"* → aggression dial
- *"Wrap the session"* → PARK

## Credit & disclaimer

Built for authorized bug bounty hunting **only** — in-scope, rules-of-engagement-compliant, safe-harbour programs. The skill's constitution enforces this; users are still responsible for reading each program's rules themselves. The name nods to a certain whistleblower's discipline: log everything, disclose everything, before anyone asks.

## License

MIT
