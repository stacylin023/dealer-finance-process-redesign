# Stage 2: Current-State Process Map

> **Status:** Draft for review. Based on the author's experience as a dealership Business Manager, 2024–25. Steps inside Angle Finance are assumptions (dashed boxes on the map).

![Current-state swimlane map](diagrams/current-state-swimlane.png)

[View the scalable SVG version](diagrams/current-state-swimlane.svg)

## Notation (BPMN basics)
| Symbol | Meaning |
|---|---|
| Thin circle | Start event |
| Thick circle | End event |
| Rounded box | Task (one action by one actor) |
| Diamond with × | Exclusive decision: one path is taken |
| Diamond with + | Parallel split/join: paths happen at the same time |
| Dashed box | Assumed step inside Angle Finance |

## Happy-path steps
| # | Phase | Lane | Step | System |
|---|---|---|---|---|
| 1 | Enquiry & pre-qualification | Sales | **Start:** customer wants finance | — |
| 2 | | Sales | Brief Business Manager: vehicle, changeover figure, customer notes (e.g. rate conscious, on a visa) | — |
| 3 | | Business Manager | Serviceability interview: employment, visa, living situation, dependents, liabilities, credit history, deposit, term, timing | — |
| 4 | | Business Manager | Run serviceability calculator to check surplus | Angle portal |
| 5 | | Business Manager | **Decision:** serviceable? If tight, adjust term or deposit and re-run | — |
| 6 | Full application | Customer | Agree to finance | — |
| 7 | | Business Manager | Receipt initial deposit (usually a set amount) | Grey screen (DMS) |
| 8 | | Business Manager | Take full application in depth | Paper application folder |
| 9 | | Customer | Provide documents (payslips, proof of address, licence, secondary ID) and sign privacy consent | — |
| 10 | | Business Manager | Pass ID copy to Sales; walk customer to Aftermarket | — |
| 11a | | Sales | Draft sales contract *(in parallel with 11b)* | ERA Power |
| 11b | | Aftermarket | Present products; update sales contract if added *(in parallel with 11a)* | ERA Power |
| 12 | Lodgement & decision | Business Manager | Key and submit application after customer leaves; upload payslips | Angle portal |
| 13 | | Business Manager | **Decision:** auto-approved? If not, Angle Credit performs manual assessment (24–48 hrs) and may raise questions | Angle portal |
| 14 | | Business Manager | Submit for proof of income (POI) check (can start during manual assessment) | Angle portal |
| 15 | | Angle Credit & POI* | Verify income; leave comment with assessor's name | Angle portal |
| 16 | | Business Manager | Re-key verified income to match | Angle portal |
| 17 | Delivery preparation | Business Manager | Update sales log: deal approved | Sales log |
| 18 | | Sales | Arrange number plates, pre-delivery check, accessories fitting | — |
| 19 | | Business Manager | Confirm pickup date; calculate deposit balance; prepare finance documents | Angle portal, ERA Power |
| 20 | | Customer | Pay balance of deposit so it shows on the tax invoice | Grey screen (DMS) |
| 21 | | Business Manager | Arrange insurance with financier noted | Insurer system |
| 22 | | Insurer | Issue certificate of currency | — |
| 23 | Settlement | Customer | Sign finance documents (in person or e-sign) | E-sign |
| 24 | | Business Manager | Check documents (signatures match licence, deposit on tax invoice, certificate of currency); scan and upload settlement pack | Angle portal |
| 25 | | Angle Settlements* | Review settlement pack | Angle portal |
| 26 | | Angle Settlements* | **End:** settlement accepted | Angle portal |

After the end event (out of scope): Angle disburses funds to the dealership.

### Worked example: deposit balance (step 19–20)
Vehicle price $50,000, initial deposit $1,000, amount financed $25,000. The customer must pay a further $24,000 before pickup so the total deposit on the tax invoice matches what Angle is financing.

## Open questions
See the review notes in the decision log.
