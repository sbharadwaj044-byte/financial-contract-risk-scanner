# Validation Report — Financial Contract Risk Scanner

- Date: 2026-11-29
- Input under test: `input/sample_contract.txt` (fictional SaaS agreement, TechVendor Ltd. and Acme Corp)
- Components tested: `/scan-contract` (coordinator and three sub-agents), `/extract-obligations`, `/draft-email`
- Method: each command was run headless with `claude -p "<command> ..." --permission-mode acceptEdits`. Outputs were checked by reading the files and with small scripts (line counts, a verbatim-excerpt check, a count of "None found" rows). Because model output varies between runs, each fix was retested several times.

## Summary

| # | Test | First run | After fixes |
|---|---|---|---|
| 1 | Scan the sample contract: rating, GATE, report integrity | PASS (with a defect in the earlier committed report) | PASS (6 of 6 scans; full checks on 3) |
| 2 | Obligation extraction: only explicit duties | FAIL | PASS (9 of 9 runs) |
| 3 | Draft-email: exactly five lines | PASS | PASS (re-run on the final report) |

Two genuine issues were found and fixed, one in `obligation-agent.md` and one in `clause-agent.md`. Only these two agent files were changed.

---

## Test 1 — Scan the sample contract (rating, GATE, report integrity)

**Command:** `/scan-contract input/sample_contract.txt`

**Expected:**
- The contract contains P1-level clauses (7-day auto-renewal notice in 3.2, uncapped Customer liability in 6.1, punitive damages in 6.1, data assignment in 5.1), so the rating must be **High**.
- The report must end with exactly one gate line, and it must be `GATE: FAIL` because a P1 finding exists.
- All sections appear in the order set by `coordinator.md`.
- Quoted excerpts are word for word from the contract.
- A `None found` row appears only in a category that has no findings.

**Actual, before the clause-agent fix:**
- Rating **High**, 4 P1 findings, one `GATE: FAIL` as the last line, 12 of 12 excerpts verbatim. These parts passed.
- The earlier committed report (commit `03452e4`) had a defect. Its P2 table contained the row `Broad indemnification; exclusivity | — | None found` next to four real findings. The first validation scans did not reproduce it, which shows it is intermittent.

**Actual, after the fixes** (6 full scans of the sample contract): in the first 3 scans the rating was High, the last line was `GATE: FAIL` with exactly one gate line, there were 4 P1 rows, 0 `None found` rows, and 12 of 12 excerpts were verbatim. In the last 3 scans only the `None found` count (0) and the obligations were checked by script, and the final report on disk ends in `GATE: FAIL`.

**Result: PASS.** The core checks (rating and gate) passed on every run. The `None found` defect is covered under Issue 2.

**Observation:** the "most dangerous clause" named in the summary varies between runs (5.1 or 6.1). The rating and gate never changed.

---

## Test 2 — Obligation extraction (explicit duties only)

**Command:** `/extract-obligations input/sample_contract.txt`

**Expected:** only actions, payments or responsibilities explicitly imposed on a named party. For this contract the explicit duties are:
- TechVendor Ltd.: make the Services available (2.1) and maintain safeguards (5.2).
- Acme Corp: use the Services only for internal purposes and lawfully (2.2), pay the annual fee (4.1) and pay fees accrued up to termination (7.2).

Clause 9.2 ("All notices shall be in writing ...") is also an explicit duty on both parties, so it is acceptable if it appears.

**Actual, before the fix:** all 5 duties were listed, plus two items that are not duties:
- "Shall be liable ... for any and all losses ..." (6.1).
- "Shall remain liable for all fees for the full Renewal Term if written notice of non-renewal is not delivered ..." (3.2). In one full-report run this appeared twice.

**Result before the fix: FAIL.**

**Actual, after the fix** (3 standalone runs and 6 full scans, 9 runs in total): 0 liability or consequence items in any run. Standalone runs gave exactly the 5 duties each time. Full scans gave 5 to 8 bullets. The extra bullets were genuine: clause 2.2 split into two bullets, and clause 9.2 notices listed once for each party.

**Result after the fix: PASS.**

---

## Test 3 — Draft-email (exactly five lines)

**Command:** `/draft-email output/risk_report.md`

**Expected:** `output/summary_email.md` has exactly 5 lines in this order: subject, one-sentence risk rating, critical finding 1, critical finding 2, recommended action. No blank lines, and content taken from the report.

**Actual:** 5 lines and 0 blank lines on every run, including a final re-run on the last report. The command file and its output format were not changed, so Test 3 did not strictly need a re-run. It was run once more only because the report it reads had changed.

**Result: PASS.**

**Observation:** in one earlier run, line 4 packed two findings (5.1 and 3.2) into one line. The line count was still correct, and the final run did not do this.

---

## Issue 1 — Obligation-agent listed non-duties

**Wording analysis:**
- Clause 6.1: "Customer **shall be liable** to Vendor for any and all losses ...". The word "shall" is present, but the verb phrase is "be liable", which is a state of exposure with no action to perform.
- Clause 3.2: "Notice received after this deadline shall be ineffective, and Customer **shall remain liable** for all fees ...". This is the automatic result of missing a deadline. The only action in the clause, delivering notice, is optional ("unless Customer delivers ...").

**Root cause:** the agent's rules told it to verify that the contract contains "must, shall, agrees to or is required to" wording. That is a keyword test, and both clauses pass it. The phrase "responsibility to perform" also allowed "liable" to count as a responsibility.

**Fix** (`.claude/agents/obligation-agent.md`, one added rule, replacing an earlier example-specific draft):

> The word "shall" is necessary but not sufficient. For each candidate, ask: what must this party DO? Keep it only if the answer is an action or payment (for example pay, deliver, provide, maintain, notify, indemnify, reimburse, comply). If the only answer is "be liable", "remain liable", "bear" or "be bound" (a state, exposure or automatic result of something else), it is not an obligation. Never list the same clause twice.

The rule is general. It tests for an action and does not name clauses or amounts.

**Check that genuine duties are kept.** A small synthetic contract (kept outside the project, in the scratchpad) had one duty to indemnify, one to notify within 10 days, one to pay invoices, and two liability sentences ("shall be liable for damage caused by its own misuse" and "shall remain liable for interest" if payment is late). The scan listed exactly the indemnify, notify and pay duties and left out both liability sentences.

**Retest on the sample contract:** see Test 2, 9 of 9 runs with 0 liability items.

**Judgment call:** clause 6.1 is excluded as an obligation because it describes contingent exposure, which `clause-agent` already reports as a P1 finding. Someone could reasonably read it as a duty to compensate.

---

## Issue 2 — Clause-agent added a `None found` row beside real findings

**Evidence:** `git show 03452e4:output/risk_report.md` shows the row `| Broad indemnification; exclusivity | — | None found |` inside the P2 table, below four real findings. It also did not use the exact format `| — | — | None found |`.

**Root cause:** the P2 rule lists several clause types (indemnification, exclusivity, price escalation, data ownership). The agent wrote an "absent" row for the types it did not find. The existing rule only covered whole empty categories, so it did not forbid this.

**Fix** (`.claude/agents/clause-agent.md`, one added rule before the existing `None found` rule):

> A category table lists only clauses you actually found. Never add a row to say that a particular clause type (for example indemnification or exclusivity) is absent.

**Retest:**
- 6 full scans of the sample contract: 0 `None found` rows in every report. The P1, P2 and P3 findings were still present (4 P1 rows in the 3 scans checked in full).
- The legitimate case still works. A synthetic contract with no risky clauses gave `| — | — | None found |` in both the P1 and P2 tables, rating **Low** and `GATE: PASS`.

---

## Remaining Limitations

1. **Run-to-run variation.** Model output is not identical between runs. Wording, the named "most dangerous clause" and the bullet count in Key Obligations vary. The defect in Issue 2 was intermittent, so 6 clean scans make a recurrence less likely but do not prove it cannot happen.
2. **Severity calibration is untested.** On the synthetic contract, the clause-agent rated "Client shall be liable for damage caused by its own misuse" as P1 uncapped liability and a 1%-per-month late fee as P1 punitive penalties. Both are debatable. This was not tuned, because severity calibration was outside the two issues requested.
3. **Optional and either-party rights.** The optional 3.2 non-renewal notice and the 7.1 termination notice ("Either Party may ...") are not listed as obligations. This follows the "explicit duties only" rule, but a reader might want them. Clause 9.2 notices appear in some runs and not others.
4. **Broken-input test not run.** The solution guide's robustness prompt needs `input/broken_input.txt`, which must be created outside Claude because `input/` is protected. The coordinator's handling of unreadable input is therefore untested.
5. **One real contract.** The fixes were checked on one fictional contract plus two tiny synthetic ones. No other contract types or lengths were tried.
6. **Hook scope.** `pre_tool_use.js` allows every Bash call (`process.exit(0)` for `Bash`), so it guards only the Write and Edit tools.
7. **Project documents are out of date.** `CLAUDE.md` still says "Stage 1: project structure only" and lacks the model routing and Do Not rules the submission checklist asks for. `README.md` has no screenshot or one-paragraph description yet. These were not changed here.
8. **Run Info accuracy.** The model line in each report's Run Info is written by the coordinator model and was not independently verified.
