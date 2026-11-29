# Contract Risk Report — TechVendor Ltd. / Acme Corp (sample_contract.txt)

## Risk Rating
**High** — Clause 5.1 has Customer assign all rights in its Customer Data (including aggregated and derived data) to Vendor, with use permitted during and after the Subscription Term for any business purpose, which is a P1 finding.

## Critical Summary
The most dangerous clause is 5.1, which states "Customer grants and assigns to Vendor all right, title and interest in any Customer Data processed through the Services, including any aggregated or derived data," and Clause 6.1 also makes Customer liable "without limitation as to amount or type, including indirect, consequential and punitive damages," while Vendor's liability is capped under 6.2. The most important Customer obligation is 3.2: auto-renewal for 12-month terms unless written non-renewal notice is received "no later than seven (7) days before the end of the then-current term," and late notice leaves Customer "liable for all fees for the full Renewal Term." Before signing, negotiate 5.1 so that Customer keeps ownership of its data, Vendor receives only a license limited to providing the Services, and data is deleted or returned on termination, and calendar the non-renewal deadline well before the 7-day cutoff.

## P1 Critical Clauses

| Clause type | Excerpt | Risk explanation |
|---|---|---|
| Auto-renewal without adequate notice | unless Customer delivers written notice of non-renewal to Vendor no later than seven (7) days before the end of the then-current term. | The non-renewal window is only seven days before term end. If notice is missed, Customer is bound to another full 12-month term, and under the same clause "Customer shall remain liable for all fees for the full Renewal Term." |
| Uncapped liability | without limitation as to amount or type, including indirect, consequential and punitive damages. | Customer's liability to Vendor has no monetary cap and covers indirect, consequential and punitive damages. Vendor's liability is capped (see 6.2), so the exposure is one-sided. |
| Unilateral IP or data assignment to vendor | Customer grants and assigns to Vendor all right, title and interest in any Customer Data processed through the Services, including any aggregated or derived data. | Customer assigns ownership of its data, including derived data, to Vendor. The clause does not give Customer any reciprocal rights or licence back. |
| Asymmetric liability cap (Vendor) | shall not exceed the fees paid by Customer in the one (1) month preceding the event giving rise to the claim. | Vendor's total liability is limited to one month of fees, and the same clause excludes "loss of data". This is a very low cap compared with Customer's uncapped liability, and it weakens Customer's recourse for data loss. |

## P2 Major Clauses

| Clause type | Excerpt | Risk explanation |
|---|---|---|
| Price escalation trigger | Vendor may increase the fees on each anniversary of the Effective Date by up to fifteen percent (15%) of the fees payable in the preceding year. | Fees can rise by up to 15% each year. Under the same clause, increases "take effect automatically and shall not require Customer's consent or any amendment to this Agreement", so budget certainty is limited. |

## P3 Minor Clauses

| Clause type | Excerpt | Risk explanation |
|---|---|---|
| Termination-for-convenience timeline | Either Party may terminate this Agreement by giving the other Party not less than thirty (30) days' prior written notice. | Either party can exit on 30 days' notice, with no minimum term. This is short compared with the 12-month Initial Term and the 12-month renewal periods. |
| Notice period and delivery method | All notices shall be in writing and delivered by courier or email to the addresses stated above. | The clause sets no notice-period rules for deemed receipt. Its delivery methods also bear on the 7-day non-renewal deadline in clause 3.2. |
| Governing law | This Agreement shall be governed by and construed in accordance with the laws of the State of Delaware, United States of America, without regard to its conflict-of-laws principles. | Delaware law applies, while Customer is located in Ohio. The choice of law may affect how the liability and data clauses are interpreted. |
| Dispute resolution forum | The Parties submit to the exclusive jurisdiction of the state and federal courts located in Wilmington, Delaware. | Disputes must be brought exclusively in Wilmington, Delaware. This is a distant forum for an Ohio-based Customer and removes the option to sue elsewhere. |

## Key Obligations

### TechVendor Ltd.
- Make the Services available to Acme Corp. during the Subscription Term in accordance with the service description in Schedule A (clause 2.1: "Vendor shall make the Services available to Customer during the Subscription Term...").
- Maintain commercially reasonable administrative and technical safeguards designed to protect Customer Data against unauthorised access (clause 5.2: "Vendor shall maintain commercially reasonable administrative and technical safeguards...").
- Give all notices in writing, delivered by courier or email to the addresses stated above (clause 9.2: "All notices shall be in writing and delivered by courier or email to the addresses stated above.").

### Acme Corp.
- Use the Services only for its internal business purposes and in compliance with all applicable laws (clause 2.2: "Customer shall use the Services only for its internal business purposes and in compliance with all applicable laws.").
- Pay the annual subscription fee of USD 48,000, invoiced annually in advance and payable within thirty (30) days of the invoice date (clause 4.1: "Customer shall pay the annual subscription fee of USD 48,000...").
- Pay all fees accrued up to the effective date of termination (clause 7.2: "Upon termination, Customer shall pay all fees accrued up to the effective date of termination...").
- Give all notices in writing, delivered by courier or email to the addresses stated above (clause 9.2: "All notices shall be in writing and delivered by courier or email to the addresses stated above.").

## Run Info
- Input file: input/sample_contract.txt
- Date: 2026-11-29
- Coordinator model: sonnet
- Sub-agents used (run in parallel): clause-agent, obligation-agent, risk-agent (haiku)
- Not legal advice.

GATE: FAIL
