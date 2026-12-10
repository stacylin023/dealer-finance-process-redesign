# Decision and Assumption Log

A running record of choices made during the analysis and why, plus assumptions to validate.

## Decisions
| # | Date | Decision | Reason |
|---|---|---|---|
| D1 | 2026-12-10 | Lender is Angle Finance (independent Australian lender) | Author's direct experience with it as the dealership's in-house finance |
| D2 | 2026-12-10 | Scope runs from "customer agrees to finance" to "Angle accepts settlement" | Covers everything the dealership Business Manager touches; payout is outside the author's experience |
| D3 | 2026-12-10 | Systems shown as notes on tasks, not separate lanes | Keeps the map readable; lanes represent people/teams |
| D4 | 2026-12-10 | Start event moved earlier, to "customer wants finance" (Sales lane) | Mapping showed the salesperson handover and serviceability check happen before the customer agrees to finance, and they shape the application |
| D5 | 2026-12-10 | Improvement chosen: Angle Document Hub for remote document collection (option O3) | Top-scoring theme T1 and its root cause; see 04-future-state.md for options and design decisions FD1–FD4 |

## Assumptions
| # | Assumption | How it could be validated |
|---|---|---|
| A1 | Current state reflects 2024–25; Angle's process and systems may have changed since | Interview a current Business Manager or Angle BDM |
| A2 | Angle's internal credit and settlement steps are inferred from the dealer's view | Interview Angle credit/settlements staff |

| A3 | Angle Credit and Settlements internal steps shown as single tasks; actual internal workflow unknown | Interview Angle staff |
| A4 | Customers will trust a hub reached by typing Angle's address and a code from their BM | Usability testing with older customers |
| A5 | Automated checks (blur, glare, document type) are technically feasible at acceptable accuracy | Technical spike with Angle IT |
| A6 | AI document reading can reliably identify trustees, directors and beneficiaries from a trust deed | Test on a sample of real (de-identified) trust deeds with Angle's credit team |

## Parking lot (ideas to revisit in Stages 3–4)
- Customer document upload portal with a checklist and file-format check (raised by author, Stage 1)
- Digital e-sign that suits older or less tech-savvy customers
- Less manual paper handling and scanning at settlement
- Serviceability calculator is a separate Excel file, so figures are keyed twice (calculator, then portal)
- Paper application folder keyed into the portal after the customer leaves
