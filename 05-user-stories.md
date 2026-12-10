# Stage 5: User Stories and Acceptance Criteria

> **Feature:** Angle Document Hub for remote customer document collection (see [Stage 4](04-future-state.md)).
> Stories drafted by the author and refined against INVEST. Rules marked *(assumption)* would be confirmed with Angle Finance's credit and compliance teams.

## Epic
**As a** Business Manager, **I want** remote customers to supply complete, usable documents without repeated chasing, **so that** I stay organised and professional, deals aren't delayed or lost, and customers keep coming back and referring others.

## Prioritisation (MoSCoW)
**Must** have for a first release, **Should** have, **Could** have, **Won't** have this time.

| ID | Story | Priority |
|---|---|---|
| US1 | Secure access with a code from my BM | Must |
| US2 | See exactly which documents I need | Must |
| US3 | Told straight away if a document can't be accepted | Must |
| US4 | BM sees document progress in one place | Must |
| US5 | Checklist built for a business customer with a trust | Should |
| US6 | Key people read from the trust deed automatically, confirmed by the BM | Could |

---

### US1. Secure access with a code from my BM
**As a** remote customer who is wary of scams
**I want** to reach the hub by typing Angle's web address and a code my Business Manager gives me
**so that** I can trust I'm dealing with Angle and not a scammer.

- **AC1:** **Given** my BM has given me a reference number and one-time code, **when** I type Angle's web address and enter them correctly, **then** I see my personalised checklist.
- **AC2:** **Given** I'm on the hub's sign-in page, **when** I enter an incorrect code 3 times, **then** access is paused and I'm told to call my Business Manager. *(limit is an assumption)*
- **AC3:** **Given** my code was issued more than 72 hours ago, **when** I try to use it, **then** I'm told it has expired and to ask my BM for a new one. *(expiry period is an assumption)*

### US2. See exactly which documents I need
**As a** remote customer
**I want** to see exactly which documents I need before I start
**so that** I can gather everything in one go without back-and-forth with my BM.

- **AC1:** **Given** my checklist has been set up for my situation, **when** I sign in to the hub, **then** I see every required document, each with a plain-English description and examples of what's acceptable.
- **AC2:** **Given** I'm viewing my checklist, **when** I've completed some items, **then** I can see which items are done and which are left.

### US3. Told straight away if a document can't be accepted
**As a** remote customer
**I want** to be told straight away if a document can't be accepted
**so that** I can fix it now instead of being chased later.

- **AC1:** **Given** I've uploaded a proof of address, **when** it is older than the allowed limit, **then** I'm told it's too old, shown a list of acceptable documents, and the item stays unticked.
- **AC2:** **Given** I've uploaded a document, **when** the name doesn't match my application, **then** I'm told the name doesn't match and asked to call my BM if it's correct.
- **AC3:** **Given** I've uploaded a photo of my licence, **when** the image is too blurry to read, **then** I'm asked to hold my phone steady and try again, and the item stays unticked.
- **AC4:** **Given** I've uploaded a bank statement, **when** it's a photo or screenshot rather than a statement downloaded from my bank, **then** I'm asked to download it from my bank's app or website and upload that instead.
- **AC5:** **Given** I've uploaded a document, **when** all checks pass, **then** the item is ticked and my BM's dashboard updates.

### US4. BM sees document progress in one place
**As a** Business Manager
**I want** to see each remote customer's document progress in one place
**so that** I can stay organised and professional without chasing customers by phone and email.

- **AC1:** **Given** I've sent a document request, **when** I open the customer's application, **then** I see each required document marked as *not started*, *failed a check* or *accepted*.
- **AC2:** **Given** a customer has failed a check on the same document twice, **when** the second failure happens, **then** I get an alert with the customer's phone number and the reason it failed.
- **AC3:** **Given** all required documents are accepted, **when** the last one passes, **then** I get an alert that the pack is ready to submit.

### US5. Checklist for a business customer with a trust
**As a** Business Manager
**I want** the checklist to automatically include everything needed for a business customer that operates through a trust
**so that** I don't miss a requirement and have to go back to the customer.

- **AC1:** **Given** I've set the customer type to "business, trust", **when** the checklist is created, **then** it includes the trust deed.
- **AC2:** **Given** the customer is a trust, **when** the checklist is created, **then** it asks for each beneficiary who holds 25% or more to be named on the application. *(threshold per lender KYC policy, to be confirmed)*
- **AC3:** **Given** the trust has a company as trustee, **when** the checklist is created, **then** it requests a driver's licence and personal details for each director.
- **AC4:** **Given** a director's licence has been accepted, **when** I view the checklist, **then** that director is shown as complete, separately from the others.

### US6. Key people read from the trust deed automatically
**As a** Business Manager
**I want** the trust deed to be read automatically to identify the trustee, directors and beneficiaries
**so that** I don't miss anyone I need documents from, without reading a long legal document line by line.

- **AC1:** **Given** a trust deed has been uploaded, **when** it has been read, **then** I see a suggested list of the trustee, any directors of a corporate trustee, and named beneficiaries, each with the page it was found on.
- **AC2:** **Given** a suggested list is shown, **when** I have not yet confirmed it, **then** the customer's checklist is not changed.
- **AC3:** **Given** I've reviewed the suggested list, **when** I confirm, correct or remove people, **then** the checklist adds document requests only for the people I confirmed.
- **AC4:** **Given** part of the trust deed couldn't be read clearly, **when** the suggested list is shown, **then** I'm told which pages need a manual check.

*Design note:* this would likely use AI document reading. The BM always confirms the result before it affects the application (a human in the loop), because a missed or wrong beneficiary has compliance consequences. Feasibility is an assumption (A6 in the decision log).

---

## Non-functional requirements
| ID | Requirement | Source |
|---|---|---|
| NFR1 | **Trust:** customers reach the hub by typing Angle's address; no clickable links in requests by default | Author's experience of scam-wary customers (FD2) |
| NFR2 | **Accessibility:** meets WCAG 2.1 AA, with large text, simple language and screen-reader support | Older and less tech-savvy customers (P9) |
| NFR3 | **Privacy and security:** documents encrypted in transit and at rest; handled in line with the Privacy Act 1988 | Personal and financial documents |
| NFR4 | **Mobile first:** works on iPhone and Android phone cameras, converting photo formats automatically | E2: unreadable phone formats |
| NFR6 | **Human oversight:** any automatically extracted information is shown as a suggestion and confirmed by a person before it changes the application | Responsible lending and KYC accuracy (US6) |
| NFR5 | **Speed:** check results shown within a few seconds of upload | "Catch it straight away" principle |

## Backlog for later phases
- **Settlement pack checks:** *As a Business Manager, I want the settlement pack checked for missing pages and mismatched signatures before the customer takes delivery, so that I never have to call a happy customer back to fix paperwork.* (from P7, P8; author's Story 2 draft)
- Contract e-signing through the hub with assisted mode (P9)
- In-dealership tablet version to replace the paper application folder (P2)
