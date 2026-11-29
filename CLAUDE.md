# CLAUDE.md

This file gives Claude Code context about this project. Claude reads it automatically at the start of every session.

## Project

**Financial Contract Risk Scanner**: an individual capstone project that reviews a financial contract, flags risky clauses (P1/P2/P3), lists each party's obligations and ends with a `GATE: FAIL` or `GATE: PASS` line. It is not legal advice.

## About the Developer

- The developer is a beginner and wants to understand every step.
- Explain what you are doing and why, in simple language.
- Work one stage at a time. Do not move to the next stage until the developer asks.

## Workflow

`coordinator.md` reads the contract once, then runs three sub-agents in parallel and merges their output in a fixed order:

- `clause-agent`: P1/P2/P3 clause tables
- `obligation-agent`: key obligations for each party
- `risk-agent`: risk rating and critical summary

The coordinator adds Run Info, ends the report with `GATE: FAIL` (at least one P1 finding) or `GATE: PASS`, and writes `output/risk_report.md`.

## Commands

- `/scan-contract <path>`: full scan, writes `output/risk_report.md`
- `/extract-obligations <path>`: obligations only, writes `output/obligations.md`
- `/draft-email <report-path>`: 5-line executive summary email, writes `output/summary_email.md`

## Model Routing

- Coordinator: the session model (`sonnet`, set in `.claude/settings.json`)
- Sub-agents: `haiku` (set in each agent file)

## Folder Conventions

- `input/`: contracts to be scanned. Treat these files as read-only and never modify them.
- `output/`: generated reports (risk report, obligations, summary email, validation report).
- `.claude/agents/`: the three sub-agents.
- `.claude/commands/`: the three slash commands.
- `.claude/hooks/`: `pre_tool_use.js`.
- `coordinator.md`: merge and gate instructions.

## Restrictions

- Do not modify anything in `input/`.
- Write generated results only to `output/`.
- The PreToolUse hook blocks Write and Edit outside `output/` and the project's own files (`.claude/`, `CLAUDE.md`, `coordinator.md`, `README.md`, `.gitignore`). Do not try to bypass it. It does not check Bash commands, so do not use Bash to write outside `output/`.
- Base all findings only on the contract text. Quote excerpts exactly and do not invent clauses.
- Do not stage, commit or push to Git unless the developer asks.

## Current Stage

Phases 1 to 4 are complete: setup, core scan, the email feature and validation (see `output/validation_report.md`). Remaining work is documentation and the submission checklist.
