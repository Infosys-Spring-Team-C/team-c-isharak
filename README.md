# team-c-isharak - QA contributions (Mohamed Isharak M)

This repository is the **QA / test-engineering contribution collection** for the
SalesGenie AI project (Team C, Infosys Springboard), extracted from the canonical
repository:

- Canonical application: <https://github.com/Infosys-Spring-Team-C/Team-C>

It contains **only the QA deliverables**. It is not a mirror of the full application
and does not include the backend, frontend, AI or database implementation source.
The application itself lives in the canonical repository above; the automated tests
and gate scripts here are copied verbatim from that repository and are designed to run
against it.

## Contents

| Path | What it is |
|---|---|
| `docs/qa/` | The QA pack: test plan, scenarios, 81 test cases, API/database/integration matrices, traceability, regression suite, defect log, UAT plan and results, AI quality validation, and the milestone test reports (Milestone 2, 3 and 4). |
| `docs/qa/evidence/` | Every captured artifact behind a `PASS` in the QA pack: pytest runs, integration gates, live UAT, browser walkthroughs, schema parity, Docker/Compose checks. |
| `docs/reports/Milestone 3 report - QA.md` | Milestone 3 QA completion report for Module 5. |
| `docs/test-report.md` | Earlier headline test report. |
| `scripts/check_ai_integration.py` | Six-operation live AI gate (Groq / heuristic), asserts `used_mock` and validation. |
| `scripts/check_crm_integration.py` | Salesforce / HubSpot integration gate. |
| `scripts/check_frontend_integration.py` | 13-check frontend contract gate against a running API. |
| `scripts/qa_conversations_render.py` | Headless Streamlit render check for the Conversations page. |
| `scripts/qa_uat.py` | 25-workflow live UAT runner. |
| `tests/` | The canonical automated suite (API, AI, scoring, schema, migrations, frontend contract, e-mail delivery, integration). |
| `pytest.ini` | Pytest configuration used for the suite. |
| `postman/` | Importable Postman collection and environment for API testing. |

## How the QA work maps to the project

- **Milestone 1-2:** prospect CRUD, CSV import, lead intelligence and scoring verified
  at API and UI-contract level; test cases `TC-M1-*`, `TC-M2-*`, `TC-M4-*`.
- **Milestone 3:** Module 5 (conversation intelligence and CRM integration) verified with
  automated tests, a 25-workflow live UAT, a headless render and a browser walkthrough.
- **Milestone 4:** Module 6 (analytics dashboard) verified: four defined KPIs (SRS D-10
  resolved), a seven-column Kanban pipeline, a follow-up panel and an empty-dataset
  render. See `docs/qa/milestone4-test-report.md`.

Current verified results (after the 8 December 2026 re-run):

- Regression suite: **215 passed, 7 skipped** (`docs/qa/evidence/2026-12-08-pytest-sqlite.txt`).
- E-mail delivery (SRS D-05): file transport end to end, plus a real SMTP conversation with a
  local sink (`docs/qa/evidence/2026-12-08-email-delivery.txt`,
  `2026-12-08-email-transports.txt`).
- Mobile UI at 390x844 and desktop at 1280x900: login enforced, all six pages reachable, no
  horizontal page overflow, console error-free (`2026-12-08-browser-mobile.txt`,
  `2026-12-08-browser-desktop.txt`, `2026-12-08-browser-send.txt`).
- Frontend integration gate: **13/13 passed** (`docs/qa/evidence/2026-11-30-frontend-integration-gate.txt`).
- Live AI gate (Groq): **6/6 operations**, `used_mock=false` (`docs/qa/evidence/2026-11-30-ai-integration-gate-live-groq.txt`).

## Honest limitations

- The HubSpot private app lacks `crm.objects.contacts.read`, so the contact **read** path
  returns `403`; CRM writes and deal/activity reads work. `check_crm_integration.py`
  reports this failure and it is **not** presented as a pass.
- PostgreSQL and the Docker Compose stack were not re-run in the last pass (Docker
  unavailable); the cited PostgreSQL/Compose evidence is dated 6 November and
  27 October 2026 respectively.
- E-mail delivery is implemented, but **delivery to a real external inbox is not claimed**.
  The 8 December run used `EMAIL_DELIVERY_MODE=file` for the end-to-end path and a local
  SMTP debugging sink for the `smtp` transport; no SMTP credentials were available. The
  default mode remains `disabled`, so an unconfigured deployment still refuses to send.
- SRS D-05 is recorded as resolved by the opt-in delivery transport (default `disabled`),
  not by a production message reaching an external mailbox.
- SRS decisions D-11 (performance conditions), D-12 (UAT satisfaction definition) and
  D-13 (scoring accuracy dataset) remain open by design. No latency, satisfaction or
  accuracy figure is quoted.

## Running the checks

These scripts and tests expect the canonical application.

```powershell
# Automated suite (from a checkout of the canonical repository)
python -m pytest -q

# Live gates against a running API
$env:SALES_GENIE_BACKEND_BASE_URL = "http://127.0.0.1:8000"
$env:SALES_GENIE_BACKEND_EMAIL = "demo.qa@example.com"
$env:SALES_GENIE_BACKEND_PASSWORD = "<password>"
python scripts/check_frontend_integration.py
python scripts/check_ai_integration.py
```
