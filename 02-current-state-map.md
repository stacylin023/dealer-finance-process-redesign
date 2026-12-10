# Stage 2: Current-State Process Map

> **Status:** Happy path and exception paths validated by the author (subject-matter expert). Based on the author's experience as a dealership Business Manager, 2024–25. Steps inside Angle Finance are assumptions (dashed boxes on the map).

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
| Red E1–E4 | Point where an exception path starts (see below) |

## Happy-path steps
| # | Phase | Lane | Step | System |
|---|---|---|---|---|
| 1 | Enquiry & pre-qualification | Sales | **Start:** customer wants finance | — |
| 2 | | Sales | Brief Business Manager: vehicle, changeover figure, customer notes (e.g. rate conscious, on a visa) | — |
| 3 | | Business Manager | Serviceability interview: employment, visa, living situation, dependents, liabilities, credit history, deposit, term, timing | — |
| 4 | | Business Manager | Run serviceability calculator to check surplus | Angle serviceability calculator (downloaded Excel file, separate from the portal) |
| 5 | | Business Manager | **Decision:** serviceable? If tight, adjust term or deposit and re-run | — |
| 6 | Full application | Customer | Agree to finance | — |
| 7 | | Business Manager | Receipt initial deposit (usually a set amount) | Grey screen (DMS) |
| 8 | | Business Manager | Take full application in depth | Paper application folder |
| 9 | | Customer | Provide documents (payslips, proof of address, licence, secondary ID) and sign privacy consent (must be signed before the application is submitted, under the Privacy Act and responsible lending obligations) | — |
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
| 21 | | Business Manager | Quote and arrange insurance with financier noted (dealer earns commission; if the quote is too expensive, the customer arranges their own) | Insurer system |
| 22 | | Insurer | Issue certificate of currency | — |
| 23 | Signing, delivery & settlement | Customer | Sign finance documents (in person or e-sign) | E-sign |
| 23b | | Customer | Collect vehicle (in-house finance allows release before settlement) | — |
| 24 | | Business Manager | After customer leaves: check documents (signatures match licence, deposit on tax invoice, certificate of currency); scan and upload settlement pack | Angle portal |
| 25 | | Angle Settlements* | Review settlement pack | Angle portal |
| 26 | | Angle Settlements* | **End:** settlement accepted | Angle portal |

After the end event (out of scope): Angle disburses funds to the dealership.

### Worked example: deposit balance (step 19–20)
Vehicle price $50,000, initial deposit $1,000, amount financed $25,000. The customer must pay a further $24,000 before pickup so the total deposit on the tax invoice matches what Angle is financing.

## Notes from validation
- All documents are signed before the customer collects the vehicle, so there is nothing to chase afterwards. About 9 in 10 settlements go through without chasing paperwork.
- The settlement pack is uploaded after the customer has left.

## Exception paths (alternate flows)
| # | Trigger | What happens | How the dealer finds out | Impact |
|---|---|---|---|---|
| E1a | Application referred: credit has questions | Credit calls the BM's direct line, or leaves a comment or phone number in the portal. BM answers and pushes the application back to credit. May loop more than once. Rejoins the happy path at POI once approved. | Refreshing the portal (unless credit happens to call) | Delay of hours to days; BM time spent checking the portal |
| E1b | Application declined | BM looks for an alternative, e.g. a third-party broker if the dealership has one. If none works: tell the customer, collect bank details, accounts refund the deposit. **Ends: deal lost.** | Portal comment or call from credit | Lost sale, lost finance and insurance income |
| E2 | Documents missing or unreadable (e.g. phone customer emails payslips in a format that won't open) | BM calls the customer (often no answer), leaves voicemail (often not listened to), emails and waits, repeats. May ask the customer to come in for help, which is hard if they live far away or work. | BM opens the attachment and finds it won't open | Days of delay; customer frustration; risk the customer finances with their bank (which can auto-approve from banking history) or cancels the deal |
| E3 | Verified income (POI) lower than keyed | BM takes the application out of approved status, updates the figures to match, and pushes it back for approval. If the system is down, it can drop into referral, which blocks document generation. | POI comment in the portal | Delay; if delivery is on a weekend, the deal stalls until Monday because the lender works weekdays only |
| E4 | Settlement pack rejected (missed scan page, pages out of order, unreadable, signature doesn't match licence) | BM pulls the paperwork, rescans all pages in order. If a signature is wrong, the customer must re-sign, which may mean coming back in after they already have the car. | Settlements rejection in the portal | Funds to the dealer are delayed; re-contacting a customer who has already taken delivery |
