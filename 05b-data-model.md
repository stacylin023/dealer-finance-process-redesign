# Stage 5b: Data Model (ERD)

> Logical data model for the proposed Angle Document Hub ([Stage 4](04-future-state.md), [user stories](05-user-stories.md)). It shows what the hub needs to store, not how a database would be built. Relationships were worked through with the author from her Business Manager experience.

## Entity relationship diagram
```mermaid
erDiagram
    BUSINESS_MANAGER ||--o{ APPLICATION : "manages"
    CUSTOMER ||--o{ APPLICATION : "applies for"
    APPLICATION ||--|{ APPLICATION_PARTY : "involves"
    PERSON ||--o{ APPLICATION_PARTY : "acts as"
    APPLICATION ||--|{ DOCUMENT_REQUIREMENT : "needs"
    PERSON ||--o{ DOCUMENT_REQUIREMENT : "must supply"
    DOCUMENT_TYPE ||--o{ DOCUMENT_REQUIREMENT : "is requested as"
    CHECKLIST_RULE }o--|| DOCUMENT_TYPE : "requires"
    CHECKLIST_RULE ||--o{ DOCUMENT_REQUIREMENT : "generates"
    DOCUMENT_REQUIREMENT ||--o{ UPLOADED_DOCUMENT : "receives"
    UPLOADED_DOCUMENT ||--|{ CHECK_RESULT : "is checked by"

    BUSINESS_MANAGER {
        int bm_id PK
        string name
        string dealership
        string phone
    }
    CUSTOMER {
        int customer_id PK
        string customer_type "personal or business"
        string business_structure "sole trader, company, trust, partnership"
        string name
        boolean previously_financed
    }
    APPLICATION {
        int application_id PK
        int customer_id FK
        int bm_id FK
        string reference_number
        string finance_product "e.g. chattel mortgage, consumer loan"
        string doc_level "low doc or full doc"
        boolean asset_backed
        string status
        datetime created_at
    }
    PERSON {
        int person_id PK
        string full_name
        date date_of_birth
        string mobile
        string residency_status
    }
    APPLICATION_PARTY {
        int application_id PK, FK
        int person_id PK, FK
        string role "borrower, guarantor, director, beneficiary"
    }
    DOCUMENT_TYPE {
        int document_type_id PK
        string name "e.g. payslip, licence, trust deed"
        string accepted_formats
        int max_age_days
        string help_text
    }
    CHECKLIST_RULE {
        int rule_id PK
        int document_type_id FK
        string condition "e.g. business_structure = trust"
        boolean mandatory "true for ID and privacy consent"
    }
    DOCUMENT_REQUIREMENT {
        int requirement_id PK
        int application_id FK
        int document_type_id FK
        int person_id FK
        int rule_id FK
        string status "not started, failed check, accepted, waived"
        int waived_by_bm_id FK
        datetime accepted_at
    }
    UPLOADED_DOCUMENT {
        int upload_id PK
        int requirement_id FK
        string file_name
        string file_format
        datetime uploaded_at
        int attempt_number
    }
    CHECK_RESULT {
        int check_id PK
        int upload_id FK
        string check_type "blur, glare, format, age, name match"
        boolean passed
        string customer_message
    }
```

## How to read it
`||` means exactly one, `o{` means zero or many, `|{` means one or many. For example, *one Uploaded Document is checked by one or many Check Results.*

## Relationships in plain English
| # | Relationship | Why |
|---|---|---|
| R1 | One **Business Manager** manages many **Applications** | Each application has one BM who sends the request and receives alerts (US4) |
| R2 | One **Customer** can have many **Applications** | A returning customer, or a customer re-applying with a different product |
| R3 | One **Application** has one or many **Document Requirements** | Mandatory items (ID, privacy consent) plus items that depend on the customer's situation (finance product, low or full doc, asset-backed or not) |
| R4 | One **Document Type** is requested as many **Document Requirements** | "Payslip" is defined once and requested on every application that needs one |
| R5 | One **Checklist Rule** generates many **Document Requirements** | Business rules such as "if trust, require trust deed" build the personalised checklist (US5) |
| R6 | One **Document Requirement** receives zero or many **Uploaded Documents** | Customers may retry after failing a check, so every attempt is kept |
| R7 | One **Uploaded Document** has one or many **Check Results** | Several checks run on every upload (US3) |
| R8 | **Application Party** links **People** to **Applications** with a role | A trust application involves directors and beneficiaries, each supplying their own documents (US5, US6) |

## Design notes
- **The BM can waive a requirement.** A Business Manager can untick a requirement that doesn't apply to their customer, so `status` includes *waived* and `waived_by_bm_id` records who did it (audit trail). *(From the author's experience.)*
- **Every attempt is kept** (`attempt_number`), so the hub can alert the BM after a second failure (US4 AC2) and report first-time pass rates.
- **Rules live in data, not code.** Angle's credit team can update which documents are needed for each scenario without a system change.

## Example queries (SQL)
These show how the success measures from [Stage 4](04-future-state.md) could be reported from this model.

**% of uploads passing all checks first time**
```sql
SELECT
  ROUND(100.0 * SUM(CASE WHEN all_passed THEN 1 ELSE 0 END) / COUNT(*), 1) AS first_time_pass_pct
FROM (
  SELECT u.upload_id, BOOL_AND(c.passed) AS all_passed
  FROM uploaded_document u
  JOIN check_result c ON c.upload_id = u.upload_id
  WHERE u.attempt_number = 1
  GROUP BY u.upload_id
) first_attempts;
```

**Most common reasons uploads fail**
```sql
SELECT c.check_type, COUNT(*) AS failures
FROM check_result c
WHERE c.passed = FALSE
GROUP BY c.check_type
ORDER BY failures DESC;
```

**Average hours from document request to complete pack, by Business Manager**
```sql
SELECT bm.name,
       ROUND(AVG(EXTRACT(EPOCH FROM (done.completed_at - a.created_at)) / 3600), 1) AS avg_hours_to_complete
FROM application a
JOIN business_manager bm ON bm.bm_id = a.bm_id
JOIN (
  SELECT application_id, MAX(accepted_at) AS completed_at
  FROM document_requirement
  WHERE status IN ('accepted', 'waived')
  GROUP BY application_id
  HAVING COUNT(*) FILTER (WHERE status NOT IN ('accepted', 'waived')) = 0
) done ON done.application_id = a.application_id
GROUP BY bm.name;
```
*(PostgreSQL syntax.)*
