# DuCO-Agent — Dual Coverage Coordination Assistant

A reproducible assessment implementation for multi-modal intake, policy-aware Coordination of Benefits (COB), mock insurer integrations, pre-authorisation drafting and patient-facing outputs.

> **Important:** This is an assessment prototype, not an insurer, TPA, medical or legal decision system. The supplied scenario does not include actual policy wordings, schedules, endorsements, network status, waiting periods, deductibles, co-payments, room limits or OPD benefits. The demo therefore labels all policy values as synthetic assumptions. No output is an approval or guarantee of payment.

## What is implemented
- Intake of PDF, image and text files (PyMuPDF, Pillow, pytesseract where installed; graceful text/demo fallback).
- Extraction and normalization of MRI findings, surgeon estimate and PT invoice data.
- CPT candidate mapping with confidence and human-review flags (not autonomous clinical coding).
- Per-person, per-claim COB planning. Under IRDAI's 29-May-2024 Health Insurance Master Circular, for indemnity policies the policyholder may choose a policy; the chosen insurer is primary and should coordinate with other insurers for admissible balance subject to policy terms. This is **not** a US birthday rule. See `docs/compliance-notes.md`.
- Explicit deductible, co-pay, sublimit, admissibility and sum-insured calculations with itemized arithmetic.
- Mock insurer API, pre-auth letters, JSON case file, cost-flow diagram and audio-briefing script.
- LangGraph workflow with typed state, conditional human-review gate, tool calls and validation/retry loop; deterministic fallback for environments without LangGraph.
- Unit tests for core calculation invariants.

## Quick start

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m src.duco.cli --input-dir data/mock_inputs --output-dir outputs --demo
streamlit run app.py
pytest -q
```

For OCR, install Tesseract separately and set `TESSERACT_CMD` if it is not on PATH. Place the real four files in an input directory and run without `--demo`. If a file is missing, the intake report marks it missing; it does not invent extracted evidence.


## Repository workflow

All development must follow a feature-branch and pull-request workflow.

1. Keep `main` protected and never push development changes directly to it.
2. Create a feature branch from the latest `main`.
3. Implement the feature and add relevant tests.
4. Use descriptive semantic commit messages.
5. Push the feature branch to GitHub.
6. Open a pull request targeting `main`.
7. Merge only after review and required CI checks pass.

Example:

```bash
git switch main
git pull origin main
git switch -c feature/intake-agent

# Implement and test changes
git add .
git commit -m "feat: add multimodal document intake"
git push -u origin feature/intake-agent
```

Pull requests should describe the implementation, testing performed,
known limitations, and any changes to system behaviour.


Create the GitHub repository as **Private**. Protect `main`: require a pull request, at least one approval, status checks, resolve conversations, and disable force pushes/deletions. Do not add real patient data or secrets. Use synthetic fixtures only. Use separate feature branches such as `feature/cob-engine`, `feature/insurer-adapters`, `feature/reporting`, `feature/ui`.

## Important modelling decisions
1. Priya's PT claim and Aarav's surgery claim are separate insured-person events. Do not pool them into one family claim.
2. A person appearing as an employee on one plan and dependent on another does not automatically mean the employee plan is always primary. The policyholder's selection and actual policy wording govern. The prototype selects a primary policy explicitly and records why.
3. A second policy is not permission to recover more than the admissible expense. Each insurer's terms and prior settlement evidence must be applied; deductibles do not automatically “roll over” unless the contract/insurer confirms it.
4. CPT descriptions are normalized from the estimate; ICD-10 diagnosis codes are not fabricated from an MRI. A clinician must confirm diagnosis coding and medical necessity.
5. Pre-auth letters are drafts for review and signature by the treating provider/patient. They are not submitted to insurers by this prototype.

## Outputs
`outputs/` receives `case_summary.json`, `financial_breakdown.csv`, `preauth_aarav_plan_a.txt`, `preauth_aarav_plan_b.txt`, `preauth_priya_plan_a.txt`, `cost_flow.svg`, `audio_briefing.txt` and `run_report.json`.

## Project structure
- `src/duco/` — extraction, COB engine, insurer adapter, agents, workflow, reporting.
- `data/mock_inputs/` — synthetic input examples clearly labelled as demo data.
- `tests/` — deterministic unit tests.
- `docs/` — architecture and compliance notes.
- `app.py` — Streamlit front end.

### Demo fixture behaviour
The three text fixtures (`*_invoice.txt`, `*_report.txt`, `*_estimate.txt`) stand in for the HR-provided binary files. The intake adapter maps them to the expected image/PDF evidence slots and marks them `synthetic_fixture: true`. Replace them with the actual PNG/PDF/JPG files for a genuine OCR/PDF demonstration. The voice transcript remains text. The validation report should pass for the synthetic fixture run, while the output remains labelled illustrative.

### Optional HTTP API

```bash
uvicorn src.duco.api:app --reload
```

- `GET /health` — health and mock-mode status.
- `POST /cases/run` — JSON body such as `{"input_dir":"data/mock_inputs","output_dir":"outputs"}`.

The API is a local assessment wrapper. It does not expose live insurer endpoints or accept production PHI safely without the security controls described in `docs/architecture.md`.
