# Redesigning Remote Document Collection for Dealer-Submitted Car Finance

**A business analysis case study by Stacy** · Process mapping · Pain point analysis · Future-state design · User stories · Data modelling

> I mapped how a car finance application moves from a dealership to Angle Finance, found that remote customers struggling to send documents was the costliest problem, and designed a lender-owned Document Hub that catches problems at the moment of upload, specified as six user stories with testable acceptance criteria.

---

## At a glance
| | |
|---|---|
| **Domain** | Australian dealership finance (F&I): dealer-submitted applications to Angle Finance, an independent lender |
| **My perspective** | Former dealership Business Manager (F&I) and insurance intermediary. The current state draws on my own experience, 2022–26 |
| **Scope** | From "customer wants finance" to "Angle accepts settlement" |
| **Problem found** | Remote customers, especially older or less tech-savvy ones, struggle to send usable documents. Problems are only found when the BM opens the email, causing days of chasing and lost deals |
| **Recommendation** | An Angle-owned Document Hub with a personalised checklist, instant checks on upload, scam-safe access, and assisted mode |
| **Deliverables** | Scope and stakeholders, current-state BPMN swimlane with exception paths, scored pain point register with 5 Whys, options analysis, future-state swimlane, 6 user stories with Given/When/Then, NFRs, ERD with example SQL, decision and assumption log |

---

## 1. Current state
Seven swimlanes, 27 steps across five phases, plus four exception paths (E1–E4) where the process breaks down.

![Current-state swimlane](diagrams/current-state-swimlane.png)

→ [Full current-state map and step table](02-current-state-map.md)

## 2. What's going wrong
I scored nine pain points by **frequency × impact** (1–5 each), grouped them into themes, and traced the top theme to its root cause with the 5 Whys.

| Rank | Pain point | Score |
|---|---|---|
| 1 | E-sign is hard for older or less tech-savvy customers | 12 |
| 2 | Paper application keyed in after the customer leaves | 10 |
| 3 | Remote customers' documents missing or unreadable | 9 |

**Top theme:** remote customers struggle to send and sign documents digitally.
**Root cause:** there is no structured channel for remote customers to submit documents with instant checks, so problems are found late by the Business Manager instead of immediately by the customer.

Not every pain point should be removed: the separate Excel serviceability calculator looks like duplicate keying, but it meets a real need for quick, anonymous estimates, so the redesign keeps it.

→ [Full pain point analysis](03-pain-point-analysis.md)

## 3. Future state
I compared three options and recommended an **Angle-owned Document Hub**:
- **Personalised checklist** built from the customer's situation (personal or business, trust structure, income type, visa, first-time or repeat)
- **Instant checks on upload:** file format, blur, glare, both sides of the licence, missing pages, document type, document age, name match
- **Scam-safe access:** no clickable link. The customer types Angle's address and a code their BM reads out, because many older customers are taught never to click links
- **Assisted mode:** after two failed attempts the BM is alerted and can guide the customer by phone using the same live checklist

![Future-state swimlane](diagrams/future-state-swimlane.png)

→ [Options analysis, design decisions and success measures](04-future-state.md)

## 4. Requirements
One epic and six prioritised user stories (MoSCoW), each with Given/When/Then acceptance criteria, plus six non-functional requirements covering trust, accessibility (WCAG 2.1 AA), privacy, mobile, speed and human oversight of AI.

> **US3.** As a remote customer, I want to be told straight away if a document can't be accepted, so that I can fix it now instead of being chased later.
> **AC1:** Given I've uploaded a proof of address, when it is older than the allowed limit, then I'm told it's too old, shown a list of acceptable documents, and the item stays unticked.

→ [All user stories and NFRs](05-user-stories.md)

## 5. Data model
A logical ERD for the Document Hub (10 entities), showing how personalised checklists, retries and check results are stored, plus example SQL to report the success measures.

→ [ERD and example queries](05b-data-model.md)

## How I measured success
Time from document request to complete pack · % of uploads passing checks first time · BM chase contacts per deal · deals lost after approval due to documents · assisted-mode use by age group.

---

## Approach
| Stage | Technique | Output |
|---|---|---|
| 1 | Scoping, stakeholder analysis | [Scope and stakeholders](01-scope-and-stakeholders.md) |
| 2 | BPMN swimlane mapping, happy path and alternate flows, SME validation | [Current-state map](02-current-state-map.md) |
| 3 | Waste categories, frequency × impact scoring, affinity grouping, 5 Whys | [Pain point analysis](03-pain-point-analysis.md) |
| 4 | Problem statement, options analysis, future-state design | [Future state](04-future-state.md) |
| 5 | User stories, INVEST, Given/When/Then, MoSCoW, NFRs | [User stories](05-user-stories.md) |
| 5b | Entity relationship modelling, SQL | [Data model](05b-data-model.md) |
| — | Decision and assumption log | [Decision log](decision-log.md) |

## Limitations and next steps
- The current state reflects my experience from 2022–26; Angle's process and systems may have changed.
- Steps inside Angle Finance are inferred from the dealer's side and marked as assumptions.
- Pain point scores are expert judgement, not measured data. Next step: validate with other Business Managers and Angle's BDM, credit and settlements teams, then usability-test the hub with older customers.

---

*Independent portfolio exercise. Not affiliated with or endorsed by Angle Finance. No confidential or customer information is included.*
