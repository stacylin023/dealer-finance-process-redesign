# Stage 4: Future State

> **Status:** Draft for review. Proposed design by the author; it has not been built or tested with Angle Finance.

## 1. Problem statement
> **The problem of** remote customers, especially older or less tech-savvy ones, struggling to send documents and complete e-signing (such as payslips, ID and the privacy consent)
> **affects** customers, Business Managers, the dealership and Angle Finance,
> **the impact of which is** days of delay chasing documents across phone, voicemail and email; customer frustration; and deals lost when customers finance with their bank instead.
> **A successful solution would** let remote customers see exactly what is needed, know immediately whether what they sent is usable, and get help without coming into the dealership, while the Business Manager sees document status in one place without chasing.

Addresses theme **T1** (pain points P5 and P9) and its root cause from [Stage 3](03-pain-point-analysis.md): *no structured channel for remote customers to submit documents with instant checks*.

## 2. Options considered
| Option | Description | Pros | Cons | Verdict |
|---|---|---|---|---|
| O1. Improve the email process | Clearer email templates listing documents and accepted formats | Cheap, fast | Problems still found late; still email-based; no status visibility | Rejected: doesn't fix the root cause |
| O2. Dealership-built upload page | The dealership builds its own upload portal | Dealer controls it | Costly for one dealer; documents still need re-uploading to Angle; privacy burden on the dealer | Rejected |
| **O3. Angle Document Hub** | Lender-owned secure hub where customers upload documents and sign consent, with instant checks and a live checklist shared with the BM | Documents land where they're needed; one build serves all dealers; easier to keep privacy-compliant; helps Angle win deals | Needs Angle investment; customers must trust it | **Chosen** |

## 3. Key design decisions
| # | Decision | Reason |
|---|---|---|
| FD1 | **Angle Finance owns the hub** | Documents end up with Angle anyway; one build works across every dealer; improves the dealer experience, so BMs keep choosing Angle; easier to secure than email |
| FD2 | **No clickable link by default.** The BM tells the customer, by phone or in person, to type Angle's web address and enter a reference number and one-time code | Many older customers have been taught not to click links after high-profile data breaches and scams. A code heard from a person they know builds trust. *(Draft: author to confirm.)* |
| FD3 | **Assisted mode.** If a customer fails a check twice, the BM is alerted and can call them, seeing the same live checklist | Keeps help human for customers who need it, without asking them to come in |
| FD4 | **Keep what works.** The Excel serviceability calculator and direct access to Angle's credit team are unchanged | Both meet real needs (Stage 3 notes on P1 and E1) |

## 4. Instant checks on upload
The guiding principle: **every problem is shown to the customer at the moment of upload, not found later by the BM.**

| Check | Example message to the customer |
|---|---|
| File type can be opened (e.g. converts iPhone HEIC photos automatically) | "We couldn't open this file. Try taking a photo instead." |
| Image is sharp, not blurred | "This photo is blurry. Hold your phone steady and try again." |
| No glare covering details | "Light is reflecting on your licence. Tilt it away from the light." |
| Both sides of the licence supplied | "Now take a photo of the back of your licence." |
| All pages present (multi-page documents) | "This looks like page 1 of 2. Please add page 2." |
| Right document type (e.g. a payslip, not a bank statement) | "This doesn't look like a payslip. Please upload your latest payslip." |
| Document is recent enough (e.g. payslip date) | "This payslip is older than 30 days. Please upload your most recent one." *(assumed rule)* |
| Name matches the application | "The name on this document doesn't match the application. Call your Business Manager if this is correct." |

## 5. Future-state process map
![Future-state swimlane map](diagrams/future-state-swimlane.png)

[View the scalable SVG version](diagrams/future-state-swimlane.svg)

| # | Lane | Step |
|---|---|---|
| 1 | Customer | **Start:** agrees to finance remotely |
| 2 | Business Manager | Create application and document request in the Angle portal |
| 3 | Business Manager | Call customer: give Angle's web address, reference number and one-time code |
| 4 | Customer | Type Angle's web address; enter reference and code |
| 5 | Document Hub | Verify code; show personalised checklist |
| 6 | Customer | Sign privacy consent online |
| 7 | Customer | Upload next document (photo or file) |
| 8 | Document Hub | Run instant checks. **If failed:** show a plain-English fix tip and let the customer retry. **After a second failure:** alert the BM, who calls and guides the customer using the live progress view |
| 9 | Document Hub | Tick item off; update the BM's dashboard live |
| 10 | Document Hub | **Decision:** all items done? If not, return to step 7 |
| 11 | Document Hub | Alert BM: documents complete |
| 12 | Business Manager | Review and submit application with documents already attached |
| 13 | Angle Credit* | Assess application (existing process) |
| 14 | — | **End:** decision made; rejoin current process at POI |

## 6. What changes vs the current state
| Current state | Future state |
|---|---|
| Documents arrive by email; problems found when the BM opens them | Problems caught at upload and explained to the customer straight away |
| BM chases by phone, voicemail and email | BM sees a live checklist and is alerted only when help is needed |
| Customer may need to come in for help | Assisted mode by phone |
| Status unknown until the customer replies | Customer and BM both see what's done and what's left |
| Documents emailed to the dealer, then uploaded to Angle | Documents go straight into Angle's system |

## 7. How we'd measure success
| Measure | Why it matters |
|---|---|
| Time from document request to complete pack | Main delay in E2 |
| % of uploads passing checks first time | Shows whether guidance is clear |
| Number of BM chase contacts per deal | BM time saved |
| Deals lost after approval due to document issues | The highest-impact outcome |
| Assisted-mode usage by customer age group | Checks the design works for less tech-savvy customers |

## Out of scope (possible later phases)
- Extending the hub to e-signing the finance contract (P9) and settlement documents (P7, P8)
- In-dealership use on a tablet to replace the paper application folder (P2)
