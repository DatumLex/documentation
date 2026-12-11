# DevOps — Req Track (Requirements Traceability)

### Introduction

This document defines the **Req Track (Requirements Tracking)** process, rules, and evidence for the **LegacyTech** team in the **DatumLex** project, fulfilling Sprint 4 task [#209 — Trace Requirements to Delivery](https://github.com/DatumLex/datumlex-core/issues/209).

Software is a technological tool built to solve a real-world problem. The goal of **Req Track** — led by the **Product Owner (PO)** together with the team — is to keep **two-way traceability** between the client's problem and versioned code:

- **Forward (from client to code):** show how a real client need becomes a solution proposal, requirement, prioritized Product Backlog item, Definition of Ready (DoR) check, Sprint Backlog task, version control change (branch, commit, Pull Request), automated test, and PO acceptance.
- **Backward (from code to client):** let any reviewer open a file or Pull Request in `datumlex-core` and follow the links back to the original business requirement.

---

### 1. Definition of Req Track and the `Development != DevOps` boundary

In our engineering workflow, **Development (Req Track)** and **DevOps** work together through verifiable evidence:

- **Req Track (Problem → Version Control):** ensures the team builds **the right product**, following **People → Processes → Tools**, connecting `Client (Problem)` → `Solution Proposal` → `Solution / Requirements` → `MVP` → `Product Backlog` → `DoR` → `Sprint Backlog` → `Version Control`, while keeping `Docs` updated.
- **DevOps Pipeline (Version Control → Operations):** ensures the product is built, tested, and delivered **the right way**, connecting [Continuous Integration (CI)](continuous-integration.md), [Unit Tests](test-units.md), PostgreSQL integration tests, QA, [Continuous Deployment (CD)](continuous-deployment.md), and monitoring.

![Development != DevOps — Req Track reference diagram](assets/development-vs-devops-req-track.png)

```mermaid
flowchart LR
    C["Client (Xertica)<br/>Real problem"] <--> PS["Solution Proposal<br/>Vision · Personas · PDF v3.0"]
    PS --> REQ["Solution / Requirements<br/>client-alignment · roadmap"]
    REQ -->|MVP| PB["Product Backlog<br/>Epic · User Story · MoSCoW · Planning Poker"]
    PB -->|DoR| SB["Sprint Backlog<br/>Tasks · Assignees · Dependencies"]
    SB --> VC["Version Control (Git)<br/>Branch · Commit · PR · Code"]
    VC --> CI["CI / Tests / DB / QA<br/>Two-stage pipeline"]
    CI --> CD["CD / Monitoring<br/>Controlled release"]
    REQ -.-> DOCS["Docs (DatumLex/documentation)"]
    PB -.-> DOCS
    SB -.-> DOCS
    CI -.-> DOCS
    CD -.-> DOCS
```

---

### 2. Scrum Problems Found and DevOps Controls Applied

The Sprints 1–3 review and Sprint 4 CI diagnosis found real process gaps. Instead of hiding them, the team recorded each gap and added process and DevOps controls in Sprint 4:

| Problem identified | Observed impact | How we address it with Process + DevOps |
|---|---|---|
| Incomplete traceability in commits and PRs | Hard to trace which requirement or task generated a code change (e.g., PR `#197` did not include `Refs #132` in the commit message). | Standardize branches/commits and enforce [`.github/pull_request_template.md`](https://github.com/DatumLex/datumlex-core/blob/main/.github/pull_request_template.md) with `Refs #`, `DoR`, and `DoD` sections. |
| Stories without recorded `Readiness review` or estimates | Harder to plan sprint capacity and verify when a story became ready (DoR). | Apply [Definition of Ready](../agile/definition-of-ready.md) before `Backlog → Ready` and log a `Readiness review` comment on the issue (applied on `#209`). |
| Issues closed without complete documentation evidence | Tasks closed based only on code (e.g., `#131` without a separate contract document), risking premature completion. | Require [Definition of Done](../agile/definition-of-done.md) evidence before closing and keep parent User Stories open when acceptance criteria are partial. |
| Outdated or coupled tests | Behavior regressions when contracts or environments change. | Update and expand unit and integration tests alongside feature work ([`test-units.md`](test-units.md)). |
| Independent workflows without a shared quality gate | Wasted runs and lint/unit failures reaching slower integration stages. | Consolidate into one two-stage pipeline (`Commit Build` → `Secondary Build` in [`continuous-integration.md`](continuous-integration.md), PR `#216`). |
| Gap between closed child tasks and parent story completion | Child tasks closed (`2/2`) while parent User Story criteria remain partial (e.g., US-38 `#130`). | Separate technical task closure from **PO value acceptance** on the User Story, logging explicit gaps and monitoring task SLA. |

#### Controls at each Req Track stage

| Stage | Main risk | Rule and artifact in DatumLex |
|---|---|---|
| **Solution proposal** | Undefined goal or disconnect from user pain. | Document problem, users, value, and 36-month sustainability in [Product Vision](../product/product-vision.md), [Personas](../product/personas.md), [Market References](../product/market-references.md), and [Architecture, Costs & Support Proposal v3.0](../presentation/DatumLex_Plano_Arquitetura_Escalabilidade_Custos_Suporte_v3.pdf). |
| **Requirements** | Ambiguous or informal scope changes. | Log every client alignment with date, source, and impact in [Client Alignment](../product/client-alignment.md). |
| **MVP** | Uncontrolled scope growth under fixed deadlines. | Keep academic schedule and cost fixed while adapting scope guided by the Vision in [Product Roadmap](../product/product-roadmap.md) and `Won't Have this time` in [README](../README.md#wont-have-this-time--sprints-13). |
| **Product Backlog** | Incomplete stories or unclear business priority. | Organize `Epic → User Story → Task` in the [GitHub Project](https://github.com/orgs/DatumLex/projects/1), prioritize with **MoSCoW**, and estimate relative effort with **Planning Poker** ([guide](../agile/moscow-and-planning-poker.md)). |
| **Definition of Ready (DoR)** | Starting work without clear inputs or acceptance criteria. | Check and record [Definition of Ready](../agile/definition-of-ready.md) before moving an item to `Ready`. |
| **Sprint Backlog** | Missing owners, hidden blockers, or stale tasks. | Break ready stories into assigned tasks with clear dependencies and track execution deadlines (SLA monitor in Sprint 4). |
| **Version control** | Code not linked to tasks or direct pushes to `main`. | Follow [Branch Standards](../development/branch-standards.md), [Commit Standards](../development/commit-standards.md), and merge only via reviewed Pull Requests. |
| **CI Pipeline** | Broken code or regressions reaching `main`. | Block merges with mandatory two-stage CI checks ([`continuous-integration.md`](continuous-integration.md)). |
| **Definition of Done (DoD)** | Premature closure without tests or PO validation. | Verify acceptance criteria, test/CI evidence, updated docs, and explicit PO review ([`definition-of-done.md`](../agile/definition-of-done.md)). |

---

### 3. Responsibilities (People → Processes → Tools)

| Role | Scrum focus | Responsibility in Req Track |
|---|---|---|
| **Product Owner (PO)** — Pedro Mattos | Macro management (Vision, ROI, scope, priority, releases) | Capture client needs (Xertica), maintain Product Vision, Roadmap, and value-ordered Backlog, review acceptance criteria, record PO acceptance, and manage gaps. |
| **Scrum Master (SM)** — Ed Wilson | Process and impediment removal | Facilitate Scrum events (Planning, Daily, Review, Retrospective), protect board accuracy, support traceability docs, and handle blocker/SLA escalations. |
| **Developers** — Abimael Souza, Johnatan Coelho | Micro management and technical delivery | Break stories into tasks, confirm technical readiness (DoR), link branches/commits/PRs to issues, and implement code and automated tests. |
| **Reviewer / QA (shared team responsibility)** | Quality and independent verification | Review PRs independently, verify acceptance criteria, test results, and DoD compliance before merge. |
| **DevOps** | Automation and delivery reliability | Maintain two-stage CI, PR traceability template, SLA monitoring, controlled CD, and auditable evidence. |

---

### 4. MVP Evolution — Planned vs. Delivered (Sprints 1 to 4)

Delivery followed fixed academic sprint deadlines while adapting scope based on Product Vision and real technical findings:

| Milestone / Sprint | Planned scope | Actually delivered scope and real adjustments | Main evidence |
|---|---|---|---|
| **Sprint 1** *(Sep/2026)* | DataJud → PostgreSQL DW → API → Dashboard pipeline for **TJDFT** (Civil Liability, 2023+) with initial merit indicator. | **Delivered:** **TJDFT** DataJud ingestion, dimensional model, initial merit indicators, charts, and dashboard filters. | `88/89` Sprint 1 issues closed; Sprint 1 review deck. |
| **Sprint 2** *(Oct/2026)* | Deepen Civil Liability with TJDFT + STJ + BDJur, explainable NLP, multiselect filters, and **PDF** export (moved from Sprint 3 on Sept 22–25). | **Delivered with documented pivot:** added **TJSP** (`TJDFT + TJSP`), decision summary reading, initial NLP, and **PDF** export. **BDJur** hit technical access blockers (documented in [PR #180](https://github.com/DatumLex/datumlex-core/pull/180)), so the team pivoted to **Pangea/BNP** and **Senado RIL**. | `34/46` issues closed; PRs `#178`–`#192`. |
| **Sprint 3 Review** *(Nov 23, 2026 — `main`)* | **XLSX export (US-38)**, source-grounded AI narratives (**US-39**), expanded subjects, and professional workflow. | **Delivered on `main` and demoed to client:** expanded to **9 courts** (`STJ`, `TJDFT`, `TJSP`, `TJMG`, `TJRJ`, `TJRS`, `TJPR`, `TRF1`, `TRF3`), ~**28k official records** (`13,594` DataJud + `11,403` jurisprudence + `2,771` precedents + `142` doctrines), **248** lexical precedent links, **8 decisions / 24 literal evidences** (NLP v2), **Excel (`.xlsx`) export**, two **Google Gemini** source-grounded chats, and **398 passing tests**. Administrative RBAC (`Master / Admin / Padrão`) by court was added for security while keeping one shared analytical dashboard. | PRs `#197`, `#198`, `#199`, `#200`, `#201`, `#203`, `#205`; Sprint 3 presentation (`Nov 23`). |
| **Solutions Fair Hardening** *(Nov 25 – Dec 3, 2026 — branch `fix/recover-datumlex-delivery`)* | Consolidate cloud architecture, 36-month cost/support proposal, and NLP upgrades for the Solutions Fair. | **Demoed to client and recorded in PDF v3.0:** expanded dataset to **32,000+ records** and **46 curated decisions / 135 literal evidences**, `spaCy + scikit-learn TF-IDF` engine, and SonarCloud Quality Gate in [PR #208](https://github.com/DatumLex/datumlex-core/pull/208) *(kept outside `main` — `CLOSED` without merge; `main` retained the Nov 23 baseline)*. After the Solutions Fair (`Dec 3`), the Railway backend was shut down to avoid cloud charges. | [PDF v3.0](../presentation/DatumLex_Plano_Arquitetura_Escalabilidade_Custos_Suporte_v3.pdf); [sprint-3-delivery.md](../agile/sprint-3-delivery.md). |
| **Sprint 4 — Engineering & DevOps** *(Dec/2026 — `main`)* | Demonstrate `Development != DevOps` with Req Track, CI, unit/PostgreSQL tests, controlled CD, and monitoring (`#209`–`#214`, `#219`). | **In validation on `main`:** strict Ruff ([PR #215](https://github.com/DatumLex/datumlex-core/pull/215)), two-stage CI + PR template ([PR #216](https://github.com/DatumLex/datumlex-core/pull/216)), SLA monitor ([PR #217](https://github.com/DatumLex/datumlex-core/pull/217)), expanded unit tests ([PR #218](https://github.com/DatumLex/datumlex-core/pull/218), [PR #221](https://github.com/DatumLex/datumlex-core/pull/221)), gated Render CD and API health check ([PR #220](https://github.com/DatumLex/datumlex-core/pull/220)), and this **Req Track (`#209`)** deliverable. | [continuous-integration.md](continuous-integration.md), [continuous-deployment.md](continuous-deployment.md), [test-units.md](test-units.md), and this document. |

---

### 5. End-to-End Case Study (Issue `#209`): US-38 — Export Research Data as a Spreadsheet

As requested in task [#209](https://github.com/DatumLex/datumlex-core/issues/209), full traceability is shown below using **US-38 (`#130`)** — from the original client need to code, tests, documented gaps, and Sprint 4 process fixes.

#### Step 5.1 — Client Need → Solution Proposal → Requirement

| Link | Verifiable evidence | Summary |
|---|---|---|
| **Vision & Pain Points** | [product-vision.md](../product/product-vision.md) · [personas.md](../product/personas.md#persona-3--researcher-or-legal-operations-professional-secondary) | Lawyers, researchers, and legal operations staff spend repetitive time collecting fragmented court portals and need structured spreadsheet exports with metadata to audit and continue analysis outside the app. |
| **Original client request (Xertica)** | [client-alignment.md](../product/client-alignment.md#decision-history) *(Sept 15, 2026 exchange, ~00:33–00:44)* | Answering the PO's 9 questions, the client confirmed that both **PDF and spreadsheet** exports are important: PDF supports legal opinions and client meetings, while **spreadsheets** support deeper research and legal operations. |
| **Scope & release decision** | [client-alignment.md](../product/client-alignment.md#september-22-proposal-and-september-25-review) *(Sept 22 & Sept 25, 2026)* | The PO proposed moving PDF to Sprint 2 and keeping **spreadsheet (XLSX)** export in **Sprint 3**; the client endorsed this sequence on Sept 25, reconciled in the backlog on Oct 7. |
| **Roadmap** | [product-roadmap.md](../product/product-roadmap.md#sprint-3--exports-grounded-narratives-and-expanded-subjects) | Sets XLSX export as part of the official Sprint 3 delivery (`Nov 2 – Nov 22, 2026`). |

#### Step 5.2 — Product Backlog (Epic → User Story → Acceptance Criteria)

| Level | Item / Link | Recorded details |
|---|---|---|
| **Product View (README)** | [US-16 in Product Backlog](../README.md#product-backlog) | `Should Have` · `5 SP` · Sprint 3 — *"As a legal operations professional, I want to export filtered evidence and analytical metadata to XLSX, so that I can audit and continue the research in a spreadsheet."* *(Product README IDs and Project implementation IDs are independent, as explained in [moscow-and-planning-poker.md](../agile/moscow-and-planning-poker.md#keep-the-readme-and-project-consistent)).* |
| **Epic** | [#126 — Epic 11: Professional Reports, Exports, and Grounded AI](https://github.com/DatumLex/datumlex-core/issues/126) | Milestone: `Sprint 3` · Groups `US-38 (#130)` and `US-39 (#133)` after PDF (`#127`) moved to Sprint 2 (`#160`). |
| **User Story (Implementation)** | [#130 — US-38: Export Research Data as a Spreadsheet](https://github.com/DatumLex/datumlex-core/issues/130) | **Priority:** `Should Have` · **Estimate:** `5 SP` (Fibonacci) · **Milestone:** `Sprint 3` · **State:** `OPEN` *(kept open under DoD rigor due to partial criteria listed in Section 5.6)*. |

**Original Acceptance Criteria of US-38 (`#130`):**
1. *The workbook separates summary, source records, theses, methodology, and data dictionary information.*
2. *Columns, units, nulls, exclusions, IDs, and source links are documented.*
3. *Exported rows and aggregates reconcile with the selected analytical context.*

#### Step 5.3 — Definition of Ready (DoR) Check on US-38 (`#130`)

Applying the [definition-of-ready.md](../agile/definition-of-ready.md#readiness-checklist) checklist to `#130` entering Sprint 3:

| DoR Criterion | Evidence available before Sprint 3 | Status |
|---|---|---|
| **Clear outcome and scope** | User Story in `As a / I want / so that` format, parent Epic `#126`, scope and boundaries written in `#130`. | ✅ Met |
| **Verifiable acceptance criteria** | 3 clear criteria in `#130` + technical safety rules (long text, formula injection, special characters, export limits) in `#131`. | ✅ Met |
| **Sufficient rules and inputs** | Links to canonical analytical context (`#165` / `#164`), data dictionary (`#104`), and evidence schema (`#114`). | ✅ Met |
| **Start dependencies resolved** | Dynamic filters and DataJud/corpus baseline integrated in Sprint 2 (`#164`, `#127`). | ✅ Met |
| **Access available** | `datumlex-core` repository, Python/Django environment, and developer permissions available. | ✅ Met |
| **Feasible plan & estimate** | `5 SP` adopted on `2026-09-17` ([user-stories.md](../agile/user-stories.md#sprint-3)) and child tasks `#131`/`#132` assigned to `JohnatanCoelho`. | ⚠️ Partial *(parent `#130` had no assignee or recorded start dates)* |
| **Validation planned** | `Evidence` and `Completion evidence` sections defined on `#130`, `#131`, and `#132`. | ✅ Met |
| **Formal `Readiness review` comment** | No formal `Readiness review` comment was logged on `#130` before implementation started. | ❌ **Gap G-01** *(recorded in Section 5.6 and fixed in Sprint 4)* |

#### Step 5.4 — Sprint Backlog → Version Control (Tasks, Branch, Commits, PRs, Code)

| Link | Verifiable artifact | Date / Owner | Traceability note |
|---|---|---|---|
| **Task 1 (Contract)** | [#131 — TASK: Specify the spreadsheet export contract](https://github.com/DatumLex/datumlex-core/issues/131) | Closed · `JohnatanCoelho` | Linked to `#130`; closed referencing PR `#197` code without a separate written contract file (**Gap G-02**). |
| **Task 2 (Implementation & Tests)** | [#132 — TASK: Implement and test spreadsheet export](https://github.com/DatumLex/datumlex-core/issues/132) | Closed `2026-11-13` · `JohnatanCoelho` | Delivery comment with 6 passing tests + traceability follow-up comment on `2026-11-18`. |
| **Branch** | `feat/132-Implement-spreadsheet-export` | `JohnatanCoelho` | Follows `<type>/<issue-number>-<description>` from [branch-standards.md](../development/branch-standards.md), explicitly referencing `#132`. |
| **Main Commit** | [`2630d2b`](https://github.com/DatumLex/datumlex-core/commit/2630d2be5bc308a5944c644a3b1d5e912bdf8925) (`feat: new export in excel the datas`) | `2026-11-13` · `JohnatanCoelho` | Adds OOXML (`.xlsx`) generator, `/api/report.xlsx/` route, frontend download action, and 6 tests. *Omitted `Refs #132` in commit message* (**Gap G-03**). |
| **Main Pull Request** | [PR #197 — `feat: new export in excel the datas`](https://github.com/DatumLex/datumlex-core/pull/197) | Merged `2026-11-13` into `main` | Files changed: `backend/src/routes/excel_report.py`, `backend/src/services/excel_report.py`, `backend/tests/test_excel_report.py`, `backend/config/urls.py`, `backend/src/accounts/middleware.py`, `backend/README.md`, `frontend/src/App.jsx`, `frontend/src/api.js`. |
| **Follow-up PR (Filters)** | [PR #200 — `fix(filters): group duplicate CNJ subject names...`](https://github.com/DatumLex/datumlex-core/pull/200) (commit [`f477e89`](https://github.com/DatumLex/datumlex-core/commit/f477e8956d29d1d145fbbb54ca3cfa734aa61de2)) | Merged `2026-11-16` into `main` · `Bima0195` | Preserved grouped CNJ subject filters and duplicate-free counts in exports. |
| **Auditable Source Code on `main`** | [`backend/src/routes/excel_report.py`](https://github.com/DatumLex/datumlex-core/blob/main/backend/src/routes/excel_report.py) · [`backend/src/services/excel_report.py`](https://github.com/DatumLex/datumlex-core/blob/main/backend/src/services/excel_report.py) | `main` | Builds a valid `.xlsx` workbook inside a PostgreSQL `REPEATABLE READ READ ONLY` transaction with 4 sheets (`Documentos`, `Indicadores`, `Trimestres`, `Contexto`), formula-injection protection (`t="inlineStr"`), invalid XML stripping, leading-zero preservation for CNJ IDs, and `Cache-Control: no-store`. |

#### Step 5.5 — Test & Validation Evidence (Filters, Records, and Safety)

| Evidence | Link / Source | What it proves |
|---|---|---|
| **Automated XLSX test suite (6 tests)** | [`backend/tests/test_excel_report.py`](https://github.com/DatumLex/datumlex-core/blob/main/backend/tests/test_excel_report.py) | 1) `test_all_documents_filters_and_types`: `GET /api/report.xlsx/?start=2023-01-01&end=2023-12-31&subject=10433` returns HTTP `200`, `spreadsheetml.sheet` content type, `Cache-Control: no-store`, header + **105 expected rows = 106 rows**, CNJ ID preserved as `inlineStr` (`00000000020238070001`), and empty filters (`start=2024-...` or `subject=999999`) return only the header row (`1` row).<br/>2) `test_permissions_validation_and_method`: TJDFT-only user gets `403` for `STJ`/`TJDFT,STJ`, `400` for `< 2010` or `outcome=granted`, `405` on `POST`, and `401` when logged out.<br/>3) `test_formula_text_xml_escaping_and_numbers`: `=HYPERLINK(...)` is saved as literal text (zero `<f>` formula tags).<br/>4) `test_explicit_utf8_and_unicode_roundtrip`: accents, symbols, and Unicode preserved in strict UTF-8.<br/>5) `test_malformed_controls_and_surrogates`: invalid control chars/surrogates stripped cleanly.<br/>6) `test_large_unicode_export_and_literal_formula_prefixes`: **10,000-row** export with zero executable formulas (`=`, `+`, `-`, `@`). |
| **Two-stage CI run on `main`** | [GitHub Actions Run #48445321320](https://github.com/DatumLex/datumlex-core/actions/runs/48445321320) *(via [PR #216](https://github.com/DatumLex/datumlex-core/pull/216))* | Executes `backend/tests/test_excel_report.py` in the isolated PostgreSQL **Secondary Build** (`291` PostgreSQL tests passing in the latest validation recorded in [`continuous-integration.md`](continuous-integration.md)). |
| **Browser export verification (Sprint 3 audit)** | `auditoria/evidencias/browser-exports.log` *(Sprint 3 audit log)* | Confirmed valid `.xlsx` download (ZIP signature header) and HTTP `200 application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` from `/api/report.xlsx/`. |

#### Step 5.6 — Explicit Gap Log (Issue `#209` Criterion 4) and Sprint 4 Process Fixes

Following issue `#209`'s rule (*"Record any missing link as a gap"*), every missing or partial link found in the US-38 audit is logged below:

| ID | Stage | Real gap found in audit | Impact on US-38 (`#130`) | Corrective action applied or planned |
|---|---|---|---|---|
| **G-01** | **DoR** | No formal `Readiness review` comment on `#130` and no actual start date recorded on `#131`/`#132` before coding started. | Sprint 3 start timeline had to be inferred from the commit date (`Nov 13`). | In Sprint 4, the PO logged a `Readiness review` on `#209` (`Dec 9`) before starting work, and the new PR template requires a **Readiness (DoR)** section. |
| **G-02** | **Sprint Backlog / Spec (`#131`)** | Task `#131` (*Specify the spreadsheet export contract*) was closed without a separate written contract file, citing PR `#197` code instead. | Workbook rules exist in code (`excel_report.py`) and tests, not in a pre-code spec doc. | Documented transparently on `#131` (`Nov 18`) and in this traceability record; future spec tasks require a versioned contract artifact before closure. |
| **G-03** | **Version Control (`#132` / PR `#197`)** | Commit `2630d2b` and PR `#197` omitted `Refs #132` / `Resolves #132` (only the branch name `feat/132-...` and later comments linked the issue). | Automatic Git → Issue link was incomplete at merge time. | In Sprint 4, [PR #216](https://github.com/DatumLex/datumlex-core/pull/216) added [`.github/pull_request_template.md`](https://github.com/DatumLex/datumlex-core/blob/main/.github/pull_request_template.md) requiring `Refs #<task>`, `DoR`, and `DoD` on every PR. |
| **G-04** | **Acceptance Criteria / Product (`#130`)** | Original US-38 criteria asked for separate *summary, source records, **theses**, methodology, and **data dictionary*** sheets plus *source links*. Current `routes/excel_report.py` generates 4 sheets (**`Documentos`**, **`Indicadores`**, **`Trimestres`**, **`Contexto`**) — still missing dedicated **Theses** and **Data Dictionary** sheets, per-row **source links**, and `outcome != "all"` filtering (returns HTTP `400`). | Delivery covers safe, filtered DataJud and indicator exports, but does **not** fully satisfy all 3 US-38 criteria. | Under DoD rigor, **US-38 (`#130`) remains `OPEN` with Partial PO Acceptance** and explicit follow-up gaps instead of being falsely marked 100% Done. |
| **G-05** | **PO Acceptance / Closure** | No formal `Product Owner acceptance` comment existed on `#130` at the end of Sprint 3. | Business value verdict and gap decision were not formally recorded on the story. | PO **Partial Acceptance** review logged on `#130` (`2026-12-11`) and linked to `#209` for professor review. |

---

### 6. Req Track Completion Criteria (Issue `#209` DoD)

- [x] Original client need linked to US-38 (`#130`) and its acceptance criteria.
- [x] Definition of Ready (DoR) verified for US-38 with met criteria and gaps recorded.
- [x] Explicit chain linked from `Epic #126` → `US-38 #130` → `Tasks #131/#132` → `branch`, `commits`, `PRs #197/#200`, and source files.
- [x] Automated tests (`test_excel_report.py`), CI run (`runs/48445321320`), and export validation linked.
- [x] All missing links and partial acceptance criteria explicitly logged as gaps (`G-01` to `G-05`).
- [ ] Live Product Owner walkthrough with the professor (`2026-12-11`) and feedback recorded on `#209`.

---

### References

- [Issue #209 — Trace Requirements to Delivery](https://github.com/DatumLex/datumlex-core/issues/209)
- [Product Vision](../product/product-vision.md) · [Personas](../product/personas.md) · [Client Alignment](../product/client-alignment.md) · [Product Roadmap](../product/product-roadmap.md)
- [Product Backlog (README)](../README.md#product-backlog) · [User Stories Catalog](../agile/user-stories.md) · [MoSCoW & Planning Poker](../agile/moscow-and-planning-poker.md)
- [Definition of Ready](../agile/definition-of-ready.md) · [Definition of Done](../agile/definition-of-done.md) · [Product Owner Guide](../agile/product-owner-guide.md)
- [End-to-End Development Process](../development/development-process.md) · [Branch Standards](../development/branch-standards.md) · [Commit Standards](../development/commit-standards.md)
- [Continuous Integration (CI)](continuous-integration.md) · [Unit Tests](test-units.md) · [Continuous Deployment (CD)](continuous-deployment.md)
