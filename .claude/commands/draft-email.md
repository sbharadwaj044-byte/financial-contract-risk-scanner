---
description: Draft a 5-line executive summary email from a risk report
argument-hint: <report-path>
---

Read the risk report at $ARGUMENTS.

Write a 5-line executive summary email to output/summary_email.md.
Use exactly these five lines, one per line, in this order:

Line 1: Subject line
Line 2: One-sentence risk rating (state the rating and the main reason)
Line 3: First critical finding (use P1 findings if any, otherwise P2)
Line 4: Second critical finding (use P1 findings if any, otherwise P2)
Line 5: Recommended action before signing

Rules:
- Use only facts from the report. Do not invent clauses or numbers.
- Keep each line to one sentence. No extra lines, headings or blank lines.
- Print the email after saving it.

If no report path is provided, use output/risk_report.md.
