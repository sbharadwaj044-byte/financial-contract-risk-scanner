# Coordinator — Financial Contract Risk Report

## Task
Produce a contract risk report for the requested contract file. If no file is specified, use input/sample_contract.txt. Follow CLAUDE.md.

## Steps
1. Read the contract file once using the Read tool.
2. Launch clause-agent, obligation-agent and risk-agent IN PARALLEL in a single step. Pass the full contract text to each agent.
3. Wait for all three agents to finish.
4. Merge their findings in this exact order without rewriting or paraphrasing:
   - Risk Rating
   - Critical Summary
   - P1 Critical Clauses
   - P2 Major Clauses
   - P3 Minor Clauses
   - Key Obligations
   - Run Info
5. Determine the gate:
   - GATE: FAIL if at least one P1 finding exists.
   - GATE: PASS if no P1 findings exist.
6. Write the complete report to output/risk_report.md.

## Output Format

# Contract Risk Report — Vendor Name or File Name

## Risk Rating

## Critical Summary

## P1 Critical Clauses

| Clause type | Excerpt | Risk explanation |
|---|---|---|

## P2 Major Clauses

| Clause type | Excerpt | Risk explanation |
|---|---|---|

## P3 Minor Clauses

| Clause type | Excerpt | Risk explanation |
|---|---|---|

## Key Obligations

## Run Info
Include input file, date, model and sub-agents used.

End the report with exactly one gate line:
GATE: FAIL
or
GATE: PASS
