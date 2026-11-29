# Contract Risk Report — TechVendor Ltd.

## Risk Rating
**High** — Section 5.1 has Customer grant and assign all rights in Customer Data, including aggregated and derived data, to Vendor, which is a P1 unilateral data assignment.

## Critical Summary
The most dangerous clause is Section 5.1, which assigns Customer Data and derived data to Vendor for any business purpose, during and after the term. The most important customer obligation is Section 3.2, which auto-renews the contract for 12 months unless Customer gives non-renewal notice at least 7 days before term end, and Customer owes all fees for the renewal if it misses that deadline. Before signing, negotiate Section 5.1 to keep Customer ownership of its data, and extend the Section 3.2 non-renewal notice period.

## P1 Critical Clauses
| Clause type | Excerpt (max 30 words) | Risk explanation |
|---|---|---|
| Auto-renewal without adequate notice | "unless Customer delivers written notice of non-renewal to Vendor no later than seven (7) days before the end of the then-current term" | Non-renewal notice is due only 7 days before term end, and late notice is ineffective. Customer would then owe fees for the full 12-month Renewal Term. |
| Uncapped liability (Customer) | "Customer shall be liable to Vendor for any and all losses, damages, costs and expenses arising out of or relating to this Agreement" | Customer's liability has no monetary cap and covers all losses relating to the Agreement or use of the Services. Vendor's liability is capped in 6.2, so the exposure is one-sided. |
| Punitive and consequential damages (Customer) | "without limitation as to amount or type, including indirect, consequential and punitive damages" | Customer may be exposed to punitive and consequential damages with no limit. This is a punitive-type exposure that is not offset for Vendor. |
| Unilateral IP or data assignment to Vendor | "Customer grants and assigns to Vendor all right, title and interest in any Customer Data processed through the Services, including any aggregated or derived data." | Customer assigns ownership of its data, including derived and aggregated data, to Vendor. The clause is drafted as a present assignment with no reciprocal rights for Customer. |

## P2 Major Clauses
| Clause type | Excerpt (max 30 words) | Risk explanation |
|---|---|---|
| Price escalation trigger | "Vendor may increase the fees on each anniversary of the Effective Date by up to fifteen percent (15%) of the fees payable in the preceding year." | Fees may rise up to 15% each year without consent. Increases compound on the prior year's fee, and no overall cap is stated. Clause 4.2 also says increases take effect automatically without amendment. |
| Customer data ownership ambiguity (scope of use) | "Vendor may use, copy, analyse, commercialise and disclose such data for analytics, product development, benchmarking and any other business purpose, during and after the Subscription Term." | Vendor's use rights are broad ("any other business purpose") and continue after termination. This conflicts with ownership language in 5.1 and gives no clear limit on use or disclosure. |
| Liability cap asymmetry (Vendor) | "shall not exceed the fees paid by Customer in the one (1) month preceding the event giving rise to the claim" | Vendor's total liability is limited to roughly one month of fees, while Customer's liability is uncapped. Recovery for Customer may be very limited. |
| Exclusion of data loss (Vendor) | "In no event shall Vendor be liable for any indirect, incidental or consequential damages, or for loss of data" | Vendor is excluded from liability for loss of data, even though Customer Data is central to the Services. Security duty in 5.2 is only "commercially reasonable", so Customer may have no remedy for data loss. |
| Broad indemnification; exclusivity | — | None found |

## P3 Minor Clauses
| Clause type | Excerpt (max 30 words) | Risk explanation |
|---|---|---|
| Termination-for-convenience timeline | "Either Party may terminate this Agreement by giving the other Party not less than thirty (30) days' prior written notice." | Either party can exit on 30 days' notice. Vendor could end service on short notice even though Customer prepays an annual fee, and 7.2 does not provide for a refund. |
| Notice periods and method | "All notices shall be in writing and delivered by courier or email to the addresses stated above." | Notices may be sent by courier or email, but no email address is given. Delivery and deemed receipt timing are not defined. |
| Governing law | "This Agreement shall be governed by and construed in accordance with the laws of the State of Delaware, United States of America" | Delaware law applies although Customer is based in Ohio. Customer may need to research and comply with a law that differs from its home state. |
| Dispute resolution forum | "The Parties submit to the exclusive jurisdiction of the state and federal courts located in Wilmington, Delaware." | Disputes must be heard exclusively in Wilmington, Delaware, which may add cost and travel for Customer. |

## Key Obligations

### TechVendor Ltd.
- Shall make the Services available to Customer during the Subscription Term in accordance with the service description in Schedule A (cl. 2.1).
- Shall maintain commercially reasonable administrative and technical safeguards designed to protect Customer Data against unauthorised access (cl. 5.2).

### Acme Corp
- Shall use the Services only for its internal business purposes and in compliance with all applicable laws (cl. 2.2).
- Shall pay the annual subscription fee of USD 48,000, invoiced annually in advance and payable within thirty (30) days of the invoice date (cl. 4.1).
- Shall pay all fees accrued up to the effective date of termination (cl. 7.2).
- Must deliver written notice of non-renewal no later than seven (7) days before the end of the then-current term, or remain liable for all fees for the full Renewal Term (cl. 3.2).
- Shall be liable to TechVendor Ltd. for any and all losses, damages, costs and expenses arising out of or relating to this Agreement or Customer's use of the Services, without limitation as to amount or type, including indirect, consequential and punitive damages (cl. 6.1).
- Grants and assigns to TechVendor Ltd. all right, title and interest in any Customer Data processed through the Services, including aggregated or derived data (cl. 5.1).
- Must give not less than thirty (30) days' prior written notice to terminate for convenience (cl. 7.1).
- Must deliver all notices in writing by courier or email to the addresses stated above (cl. 9.2).

## Run Info
- Input file: input/sample_contract.txt
- Date: 2026-11-29
- Model: Coordinator — Claude Opus 5.5 (claude-opus-5-5); sub-agents — Claude Haiku (model: haiku)
- Sub-agents used: clause-agent, obligation-agent, risk-agent (run in parallel)

---
GATE: FAIL
