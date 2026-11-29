# Financial Contract Risk Scanner

An individual capstone project that reviews a financial contract, flags risky clauses by severity, lists each party's obligations, and ends with a pass/fail gate. It is built entirely from Claude Code files (agents, slash commands and a hook), with no separate application code. It is a learning project and not legal advice.

## Features

- Severity-rated clause findings: P1 critical, P2 major, P3 minor
- Overall risk rating (High / Medium / Low) with a short critical summary
- Key obligations for each named party
- A final `GATE: FAIL` (at least one P1 finding) or `GATE: PASS` line
- A 5-line executive summary email drafted from the report (Phase 3 feature)

## How the Three Agents Work in Parallel

`coordinator.md` reads the contract once, then launches three sub-agents in a single step. Each receives the full contract text and returns one part of the report:

| Agent | Returns |
|---|---|
| `clause-agent` | P1, P2 and P3 clause tables |
| `obligation-agent` | Key Obligations for each party |
| `risk-agent` | Risk Rating and Critical Summary |

The coordinator waits for all three, merges their sections in a fixed order without rewriting them, adds Run Info, sets the gate line and writes `output/risk_report.md`.

## Models

- Coordinator: the session model, set to `sonnet` in `.claude/settings.json`
- Sub-agents: `haiku` (set in each agent file)

## How to Run

Start Claude Code in the project folder, then use the slash commands:

| Command | What it does | Output |
|---|---|---|
| `/scan-contract input/sample_contract.txt` | Full scan with all three agents | `output/risk_report.md` |
| `/extract-obligations input/sample_contract.txt` | Obligations only | `output/obligations.md` |
| `/draft-email output/risk_report.md` | 5-line executive summary email | `output/summary_email.md` |

Headless alternative: `claude -p "Follow coordinator.md for input/sample_contract.txt" --permission-mode acceptEdits`

## Output Files

- `output/risk_report.md`: the full report, ending with the gate line
- `output/obligations.md`: obligations for each party
- `output/summary_email.md`: the Phase 3 email (subject, risk rating, two critical findings, recommended action)
- `output/validation_report.md`: validation tests, fixes and known limitations

## Safety Hook

`.claude/hooks/pre_tool_use.js` runs before Write and Edit calls. It blocks writes outside `output/` and the project's own files (`.claude/`, `CLAUDE.md`, `coordinator.md`, `README.md`, `.gitignore`), so contracts in `input/` cannot be changed by those tools.

**Limitation:** the hook lets every Bash command through, so shell commands can still write anywhere.

## Folder Structure

```
contract-risk-scanner/
├── .claude/
│   ├── agents/       # clause-agent, obligation-agent, risk-agent
│   ├── commands/     # scan-contract, extract-obligations, draft-email
│   ├── hooks/        # pre_tool_use.js
│   └── settings.json # model and hook configuration
├── input/            # contracts to scan (read-only)
├── output/           # generated reports and email
├── coordinator.md    # merge and gate instructions
├── CLAUDE.md         # project context for Claude Code
└── README.md
```

## Screenshots

The following screenshots demonstrate the contract risk scanner's generated report and its key findings.

### 1. Report Overview
![Report Overview](docs/risk_report_1.png)

### 2. Critical Summary and High-Priority Risks
![Critical Summary and P1 Risks](docs/risk_report_2.png)

### 3. Medium and Low-Priority Risks
![P2 and P3 Risks](docs/risk_report_3.png)

### 4. Key Obligations and Run Information
![Key Obligations and Run Information](docs/risk_report_4.png)

### 5. Parallel Agent Launch (1 of 4)
![Parallel agent launch, part 1](docs/agents_launch_1.png)

The coordinator starts the scan and begins launching the sub-agents.

### 6. Parallel Agent Launch (2 of 4)
![Parallel agent launch, part 2](docs/agents_launch_2.png)

`clause-agent`, `obligation-agent` and `risk-agent` run at the same time.

### 7. Parallel Agent Launch (3 of 4)
![Parallel agent launch, part 3](docs/agents_launch_3.png)

Each agent returns its own section as it finishes.

### 8. Parallel Agent Launch (4 of 4)
![Parallel agent launch, part 4](docs/agents_launch_4.png)

The coordinator merges the three results and writes `output/risk_report.md`.

### 9. Hook Blocking a Write Outside `output/`
![Hook blocking a write outside output](docs/hook_blocked.png)

The PreToolUse hook rejects a write to a path outside `output/`, so the file is not created.
