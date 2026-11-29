# Contract Risk Report — TechVendor Ltd. (sample_contract.txt)

## Risk Rating
**High**: Clause 5.1 is a P1-level risk because Customer assigns all rights in its Customer Data, including aggregated and derived data, to Vendor for any business purpose during and after the term.

## Critical Summary
The most dangerous clause is 5.1, under which Customer assigns all rights in its Customer Data (including aggregated and derived data) to Vendor, which may commercialise it for any business purpose during and after the term. The most important Customer obligation is in 3.2, where the Agreement auto-renews for 12 months unless written non-renewal notice is received at least 7 days before term end, and late notice leaves Customer liable for the full renewal fee. Before signing, negotiate 5.1 to delete the assignment and limit Vendor's use of Customer Data to delivering the Services.

## P1 Critical Clauses
| Clause type | Excerpt (max 30 words) | Risk explanation |
|---|---|---|
| Auto-renewal without adequate notice | "unless Customer delivers written notice of non-renewal to Vendor no later than seven (7) days before the end of the then-current term." | Renewal is automatic for 12 months, and the non-renewal window is only 7 days. Late notice is ineffective, and Customer owes all fees for the full Renewal Term. |
| Unilateral data assignment to vendor | "Customer grants and assigns to Vendor all right, title and interest in any Customer Data processed through the Services, including any aggregated or derived data." | Customer data is assigned to Vendor outright, including derived data. Vendor may use and commercialise it for any business purpose during and after the term. |
| Uncapped liability and punitive damages | "without limitation as to amount or type, including indirect, consequential and punitive damages." | Customer has unlimited liability, including punitive damages, for any loss relating to the Agreement or its use of the Services. There is no cap. |
| One-sided liability cap | "shall not exceed the fees paid by Customer in the one (1) month preceding the event giving rise to the claim." | Vendor's liability is capped at about one month of fees, while Customer's liability is unlimited. Vendor also excludes loss of data, which leaves Customer with little recourse for data loss. |

## P2 Major Clauses
| Clause type | Excerpt (max 30 words) | Risk explanation |
|---|---|---|
| Price escalation trigger | "Vendor may increase the fees on each anniversary of the Effective Date by up to fifteen percent (15%)" | Fees can rise up to 15% each year. The increase applies automatically and needs no consent from Customer or an amendment. |

## P3 Minor Clauses
| Clause type | Excerpt (max 30 words) | Risk explanation |
|---|---|---|
| Termination for convenience timeline | "Either Party may terminate this Agreement by giving the other Party not less than thirty (30) days' prior written notice." | Either party can exit on 30 days' notice. Customer may lose the service with short notice, and Vendor can also exit with short notice. |
| Governing law | "This Agreement shall be governed by and construed in accordance with the laws of the State of Delaware, United States of America" | Delaware law applies, although Customer is based in Ohio. Customer may need to review how Delaware law affects its rights. |
| Dispute resolution forum | "The Parties submit to the exclusive jurisdiction of the state and federal courts located in Wilmington, Delaware." | Disputes must be heard exclusively in Wilmington, Delaware. This may be costly for an Ohio-based Customer. |

## Key Obligations

### TechVendor Ltd.
- Make the Services available to Acme Corp during the Subscription Term in accordance with the service description in Schedule A (cl. 2.1).
- Maintain commercially reasonable administrative and technical safeguards designed to protect Customer Data against unauthorised access (cl. 5.2).
- Give all notices in writing and deliver them by courier or email to the addresses stated in the Agreement (cl. 9.2).

### Acme Corp
- Pay the annual subscription fee of USD 48,000, invoiced annually in advance and payable within thirty (30) days of the invoice date (cl. 4.1).
- Pay all fees accrued up to the effective date of termination (cl. 7.2).
- Use the Services only for its internal business purposes (cl. 2.2).
- Use the Services in compliance with all applicable laws (cl. 2.2).
- Give all notices in writing and deliver them by courier or email to the addresses stated in the Agreement (cl. 9.2).

## Run Info
- Input file: input/sample_contract.txt
- Date: 2026-11-29
- Model: claude-sonnet-5-5
- Sub-agents used: clause-agent, obligation-agent, risk-agent (run in parallel)

GATE: FAIL
