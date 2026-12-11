# DuCO-Agent Architecture and Agent Responsibilities

## Implemented workflow

The current assessment prototype uses a sequential LangGraph workflow. It processes the supplied patient documents, prepares an illustrative COB strategy, validates the financial calculations, and routes the case for mandatory human review.

```mermaid
flowchart TD

    A[Patient documents and query] --> B[Intake Agent]

    B --> C[Clinical Evidence Extraction]

    C --> D[COB Planning]

    D --> E[Mock Insurer and Pre-authorization Drafting]

    E --> F[Financial Validation]

    F --> G[Mandatory Human Review]

    G --> H[Case Output Generation]

    H --> I[JSON, CSV, Letters, Cost Flow and Audio Briefing]
```

## Implemented components

1. **Intake:** Processes PDF, image and text inputs and extracts available evidence.

2. **Clinical Evidence Extraction:** Identifies relevant clinical findings and candidate procedure codes with confidence indicators.

3. **COB Planning:** Applies the configured synthetic policy scenarios to prepare an illustrative coordination strategy.

4. **Mock Insurer and Pre-authorization:** Prepares draft pre-authorization communications using mock insurer responses.

5. **Financial Validation:** Uses deterministic Python calculations and validation checks to identify inconsistencies and potential over-indemnification.

6. **Human Review:** Routes the case for review. The prototype does not automatically submit claims or pre-authorizations.

7. **Reporting:** Produces structured case outputs, financial summaries, draft letters, cost-flow information and an audio briefing.

## Implemented technology

- **Orchestration:** LangGraph sequential state workflow with typed state.

- **API:** FastAPI health-check and case-run endpoints.

- **Document extraction:** PyMuPDF for PDF processing and Tesseract OCR for image text extraction.

- **Financial calculations:** Deterministic Python functions.

- **Policy scenarios:** Synthetic policy fixtures and mock insurer responses.

- **Validation:** Automated financial and workflow checks.

- **Testing:** Pytest unit tests for calculation, coverage scenarios, validation and mandatory human review.

## Proposed production enhancements

The following are recommendations and are not represented as completed prototype capabilities:

- Bounded agent retries, recovery paths and conditional workflow transitions.

- Clause-level policy retrieval from verified policy schedules and endorsements, with clause IDs and effective dates.

- Secure document upload, reviewer approval and export API endpoints.

- Approved live insurer and TPA integrations through versioned adapters.

- Authentication, authorization, tenant isolation and encryption.

- Production audit trails, structured observability and data-retention controls.

- Explicit policy-version management and stronger evidence provenance.

## Safety and compliance boundaries

- Policy limits, deductibles, co-payments, exclusions and coverage conditions in the prototype are illustrative unless verified against actual policy documents.

- Financial calculations are performed by deterministic code rather than relying on LLM-generated arithmetic.

- A draft pre-authorization is not an approval or guarantee of reimbursement.

- Secondary insurer payment is not assumed without verified coordination terms and insurer confirmation.

- Human review is required before any external submission or final coverage decision.
