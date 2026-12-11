# User Stories, Priorities, and Planned Sprints — DatumLex

For the client-facing functions of the software, see the
[Product Backlog in the repository README](../README.md#product-backlog).
This detailed catalog also retains the technical and enabling stories needed to
deliver those functions. The README defines a separate product backlog with its own US numbering and
product priorities; those IDs do not map one-to-one to this implementation catalog.
The product summary creates no additional units for estimation.

## Sprint 1–4 Delivery Reconciliation (2026-12-11)

The catalog below preserves the **October 7, 2026 planning baseline** for historical traceability. As of **December 11, 2026** (following Sprint 3 Review on November 23, the Solutions Fair on December 3, and Sprint 4 DevOps validation):

- **Sprint 1 (`88/89` issues closed):** Delivered the DataJud → PostgreSQL DW → API → Dashboard foundation for **TJDFT** (only `US-23 / #74` API documentation remains open for consolidation).
- **Sprint 2 (`34/46` issues closed):** Delivered **TJDFT + TJSP** expansion, PDF export, and initial NLP; BDJur access blockers were documented in [PR #180](https://github.com/DatumLex/datumlex-core/pull/180) and superseded by **Pangea/BNP** and **Senado RIL**. Several parent stories remain `OPEN` because full DoD acceptance criteria or cross-source validations are only partially met.
- **Sprint 3 (`8/17` issues closed):** Delivered **9 courts** (`STJ`, `TJDFT`, `TJSP`, `TJMG`, `TJRJ`, `TJRS`, `TJPR`, `TRF1`, `TRF3`), Excel (`.xlsx`) export (`PR #197` / `PR #200`), grounded Gemini AI chat (`PR #205`), and auditable NLP v2 evidences. Parent stories with partial criteria (such as **US-38 / #130**) intentionally remain `OPEN` under DoD rigor rather than being prematurely closed.
- **Sprint 4 (`#209`–`#214`, `#219`):** Focuses on DevOps and end-to-end traceability (`Req Track`, two-stage CI, unit/PostgreSQL tests, controlled CD, and API health monitoring). See the full planned-vs-delivered mapping and end-to-end **US-38** trace in [devops/req-track.md](../devops/req-track.md).

## Snapshot and reading guide (Historical Baseline — 2026-10-07)

Sprint 2 scope and priority snapshot refreshed on **2026-10-07** against the live [GitHub Project](https://github.com/orgs/DatumLex/projects/1)
and `datumlex-core` issue bodies. Includes all **45 implementation user stories**:
27 planned for Sprint 1, 13 for Sprint 2, and 5 for Sprint 3. Technical/enabler
stories are included for complete traceability; they are not verbatim client requests.
Each linked issue remains authoritative for full acceptance criteria and dependencies.

**Priority** below is the verified story-level Project value. It is independent
of task priority and follows the [prioritization policy](estimation-and-prioritization.md#priority-moscow).
**Planned delivery** is not a completion claim. Apply the
[MoSCoW policy](estimation-and-prioritization.md#priority-moscow) to scope and
dependencies; a safety criterion does not make every feature Must Have.

The numeric Project field **`Estimate`** is used only on stories. Values below are
the **adopted planning estimates of 2026-09-17** for the original 42 stories.
Revalidate the affected Sprint 2 scope against the October 7 refinement;
US-43–US-45 remain **Pending** until team estimation. Each estimate covers the
story's own complete scope and applicable DoD, without counting dependencies twice.
They follow the [estimation basis](estimation-and-prioritization.md#adopted-planning-estimates).
Tasks and epics receive no points. Started Sprint 1 work is sized retrospectively;
these values do not establish historical velocity or remaining effort.

## Client outcomes and delivery scope

Calendar confirmed on **October 14, 2026**: Sprint 1 **September 7–27**;
Sprint 2 **October 5–25**; Sprint 3 **November 2–22**. Review / Planning windows
are **September 28–October 2** and **October 26–30**; final Sprint Review is
**November 23–27**. Delivery is due on each sprint's last day. See the
[complete academic calendar](../product/product-roadmap.md#academic-calendar).
This calendar update does not refresh the October 7 status/estimate snapshot.

See [client alignment](../product/client-alignment.md) and the [roadmap](../product/product-roadmap.md)
for the dated requirement history, professional audience, safeguards, and sprint
objectives. DataJud is the only Sprint 1 source. Cross-source/NLP work, dynamic
multiselect and PDF are Sprint 2; XLSX, grounded narratives, subject expansion
and professional refinement are Sprint 3. The [Sprint 2 plan](sprint-2-plan.md)
links every epic/story/task and the proposed execution sequence.

## Sprint 1

| Story / issue | User need and value | Current Priority | Planned delivery | Estimate (SP) |
|---|---|---|---|---|
| [US-01 — Validate DataJud Access and Merit Feasibility (#3)](https://github.com/DatumLex/datumlex-core/issues/3) | As the data team, I want to validate access and actual outcome evidence, so that the merit indicator is traceable. | Must Have | Sprint 1 | 5 |
| [US-02 — Document Stack, Architecture, and Scope Rationale (#4)](https://github.com/DatumLex/datumlex-core/issues/4) | As a team member, I want one consolidated technical decision document, so that I can understand and reproduce the solution. | Should Have | Sprint 1 | 3 |
| [US-03 — Define Sprint 1 Scope and Metric Methodology (#5)](https://github.com/DatumLex/datumlex-core/issues/5) | As the PO, I want an explicit scope and metric specification, so that the team implements consistent analytics. | Must Have | Sprint 1 | 5 |
| [US-04 — Produce and Validate the Conceptual and Dimensional Model (#6)](https://github.com/DatumLex/datumlex-core/issues/6) | As a data engineer, I want a conceptual DW model with explicit grain, so that the model represents merit analysis correctly. | Must Have | Sprint 1 | 5 |
| [US-05 — Produce Logical and Physical DW Models (#7)](https://github.com/DatumLex/datumlex-core/issues/7) | As a data engineer, I want detailed logical and physical models, so that the DW can be implemented with data integrity. | Must Have | Sprint 1 | 8 |
| [US-06 — Complete the Data Dictionary and Validate Modeling Artifacts (#8)](https://github.com/DatumLex/datumlex-core/issues/8) | As a team member, I want a complete dictionary and validated modeling package, so that implementation has unambiguous data definitions. | Must Have | Sprint 1 | 5 |
| [US-07 — Extract Real DataJud Records (#10)](https://github.com/DatumLex/datumlex-core/issues/10) | As a data engineer, I want a repeatable extraction for the selected scope, so that real source data feeds the pipeline. | Must Have | Sprint 1 | 8 |
| [US-08 — Transform Data and Classify Appeal Outcomes (#11)](https://github.com/DatumLex/datumlex-core/issues/11) | As a data engineer, I want deterministic outcome classification and normalized records, so that merit analytics is based on explicit source evidence. | Must Have | Sprint 1 | 8 |
| [US-09 — Load and Reconcile the Data Warehouse (#12)](https://github.com/DatumLex/datumlex-core/issues/12) | As a data engineer, I want an idempotent PostgreSQL DW load, so that the API queries reliable real data. | Must Have | Sprint 1 | 5 |
| [US-10 — Expose Merit Indicator Metrics (#14)](https://github.com/DatumLex/datumlex-core/issues/14) | As a frontend developer, I want an API for the three merit cards, so that the dashboard shows consistent real-data analytics. | Must Have | Sprint 1 | 5 |
| [US-11 — Expose Granted versus Denied Distribution (#15)](https://github.com/DatumLex/datumlex-core/issues/15) | As a frontend developer, I want a filtered outcome distribution endpoint, so that the chart reflects real appeal outcomes. | Must Have | Sprint 1 | 3 |
| [US-12 — Deploy the Backend on Railway (#16)](https://github.com/DatumLex/datumlex-core/issues/16) | As a team member, I want the backend deployed on Railway, so that the Vercel frontend can query the real DW. | Must Have | Sprint 1 | 3 |
| [US-13 — Display Real Merit Indicator Cards (#18)](https://github.com/DatumLex/datumlex-core/issues/18) | As a legal analyst, I want three real-data indicator cards, so that I can understand appeal outcomes in the selected scope. | Must Have | Sprint 1 | 3 |
| [US-14 — Display the Granted versus Denied Chart (#19)](https://github.com/DatumLex/datumlex-core/issues/19) | As a legal analyst, I want the appeal-outcome chart from the merit mockup, so that I can compare outcomes visually. | Must Have | Sprint 1 | 3 |
| [US-15 — Implement the Dashboard Filter Bar (#20)](https://github.com/DatumLex/datumlex-core/issues/20) | As a legal analyst, I want working period and outcome filters, so that I can explore the available first-sprint scope. | Must Have | Sprint 1 | 5 |
| [US-16 — Integrate the Dashboard with Real Data (#21)](https://github.com/DatumLex/datumlex-core/issues/21) | As a team member, I want the mockup implemented as a working dashboard, so that the complete pipeline is demonstrable. | Must Have | Sprint 1 | 5 |
| [US-17 — Provision PostgreSQL on Railway (#23)](https://github.com/DatumLex/datumlex-core/issues/23) | As a DevOps engineer, I want a Railway PostgreSQL environment, so that the approved DW is available to the backend. | Must Have | Sprint 1 | 3 |
| [US-18 — Deploy the Dashboard on Vercel (#24)](https://github.com/DatumLex/datumlex-core/issues/24) | As a stakeholder, I want the first-sprint dashboard accessible by link, so that I can evaluate the working product. | Must Have | Sprint 1 | 3 |
| [US-19 — Standardize Local Development (#25)](https://github.com/DatumLex/datumlex-core/issues/25) | As a developer, I want a reproducible local environment, so that I can run the solution and tests consistently. | Should Have | Sprint 1 | 5 |
| [US-20 — Document the Approved Color Palette (#27)](https://github.com/DatumLex/datumlex-core/issues/27) | As a designer, I want documented color tokens from the approved mockup, so that the dashboard and presentation remain consistent. | Should Have | Sprint 1 | 2 |
| [US-21 — Document and Apply the Dashboard Style Guide (#28)](https://github.com/DatumLex/datumlex-core/issues/28) | As a designer, I want a concise style guide for the supplied mockup, so that the implementation stays visually consistent. | Should Have | Sprint 1 | 3 |
| [US-22 — Organize Approved Brand Assets (#29)](https://github.com/DatumLex/datumlex-core/issues/29) | As a team member, I want a lightweight repository brand center, so that I can reuse approved logo assets in the product and presentation. | Could Have | Sprint 1 | 2 |
| [US-23 — Document the Analytics API (#74)](https://github.com/DatumLex/datumlex-core/issues/74) | As an API consumer, I want an accurate API reference with examples, so that I can integrate and test the dashboard reliably. | Should Have | Sprint 1 (issue scope; Project unset) | 3 |
| [US-24 — Automate Unit and Integration Tests (#78)](https://github.com/DatumLex/datumlex-core/issues/78) | As a data engineer, I want automated checks for transformations and persistence, so that data and metrics remain correct as code changes. | Must Have | Sprint 1 | 8 |
| [US-25 — Automate Functional System API Tests (#81)](https://github.com/DatumLex/datumlex-core/issues/81) | As an API consumer, I want automated black-box tests against the running backend, so that API behavior matches documented analytics. | Must Have | Sprint 1 | 5 |
| [US-26 — Automate Functional System UI Tests (#84)](https://github.com/DatumLex/datumlex-core/issues/84) | As a stakeholder, I want automated browser tests of the dashboard journey, so that the released UI behaves as expected. | Must Have | Sprint 1 | 8 |
| [US-27 — Run Static Analysis and Automated Tests in CI (#87)](https://github.com/DatumLex/datumlex-core/issues/87) | As a developer, I want repeatable CI quality checks, so that regressions are detected before release. | Should Have | Sprint 1 | 5 |

## Sprint 2

| Story / issue | User need and value | Current Priority | Planned delivery | Estimate (SP) |
|---|---|---|---|---|
| [US-28 — Integrate STJ Jurisprudence and Precedents (#97)](https://github.com/DatumLex/datumlex-core/issues/97) | As a legal professional, I want to search and retrieve relevant STJ decisions and precedents alongside TJDFT data, so that I can verify whether local decisions align with superior-court authority. | Must Have | Sprint 2 | 8 |
| [US-29 — Integrate BDJur and Approved Open Doctrine (#100)](https://github.com/DatumLex/datumlex-core/issues/100) | As a lawyer or magistrate, I want to find open doctrine related to the researched legal issue, so that the analytical result includes authoritative context beyond court counts. | Must Have | Sprint 2 | 8 |
| [US-30 — Normalize and Link Cross-Source Legal Records (#103)](https://github.com/DatumLex/datumlex-core/issues/103) | As a legal researcher, I want to navigate from an analytical result to related TJDFT, STJ, precedent, and doctrine records, so that I can audit why sources were considered related. | Must Have | Sprint 2 | 13 |
| [US-31 — Extract Legal Grounds and Thesis Candidates (#107)](https://github.com/DatumLex/datumlex-core/issues/107) | As a litigating lawyer, I want to see the grounds and theses associated with favorable and unfavorable outcomes, so that I can understand what drives the observed result. | Must Have | Sprint 2 | 13 |
| [US-32 — Validate NLP Quality with Human Review (#110)](https://github.com/DatumLex/datumlex-core/issues/110) | As a product owner and legal reviewer, I want to measure and review extraction quality, so that the product only presents NLP results at an understood reliability level. | Must Have | Sprint 2 | 13 |
| [US-33 — Expose Explainable NLP Results (#113)](https://github.com/DatumLex/datumlex-core/issues/113) | As a lawyer or magistrate, I want to inspect extracted theses with confidence and supporting evidence, so that I can verify the result before relying on it. | Must Have | Sprint 2 | 8 |
| [US-34 — Measure Adherence to Superior-Court Precedents (#117)](https://github.com/DatumLex/datumlex-core/issues/117) | As a litigating lawyer or judicial advisor, I want to compare TJDFT decisions with relevant STJ precedents, so that I can assess whether local decisions follow superior-court guidance. | Must Have | Sprint 2 | 13 |
| [US-35 — Identify Divergent Understandings (#120)](https://github.com/DatumLex/datumlex-core/issues/120) | As a lawyer or magistrate, I want to compare how TJDFT chambers or panels treat the same thesis, so that I can detect legally relevant disagreement before choosing a strategy. | Should Have | Sprint 2 | 8 |
| [US-36 — Explore Temporal Trends and Main Theses (#123)](https://github.com/DatumLex/datumlex-core/issues/123) | As a legal professional, I want to see how outcomes and legal theses evolve over time, so that I can identify changes in legal understanding without mistaking them for predictions. | Could Have | Sprint 2 | 8 |
| [US-37 — Export a Reproducible PDF Report (#127)](https://github.com/DatumLex/datumlex-core/issues/127) | As a lawyer, I want to export the current analysis as a polished PDF, so that I can attach evidence-based analytics to an opinion or present it to a client. | Must Have | Sprint 2 | 8 |
| [US-43 — Retrieve Traceable TJDFT Decision Text (#161)](https://github.com/DatumLex/datumlex-core/issues/161) | As a legal professional, I want TJDFT decision text linked to its analytical record, so that extracted grounds and theses can be checked against the original decision. | Must Have | Sprint 2 | Pending |
| [US-44 — Explore a Shared Dashboard with Dynamic Multiselect Filters (#164)](https://github.com/DatumLex/datumlex-core/issues/164) | As a lawyer, magistrate or judicial advisor, I want to combine courts, outcomes and legal sources using dynamic multiselect filters, so that I can change the analytical scope without switching dashboards. | Must Have | Sprint 2 | Pending |
| [US-45 — Validate and Publish the Sprint 2 Increment (#168)](https://github.com/DatumLex/datumlex-core/issues/168) | As the Product Owner, I want a deployed, reconciled Sprint 2 increment with evidence and known limits, so that the team and client can evaluate the complete research-to-PDF journey. | Must Have | Sprint 2 | Pending |

## Sprint 3

| Story / issue | User need and value | Current Priority | Planned delivery | Estimate (SP) |
|---|---|---|---|---|
| [US-38 — Export Research Data as a Spreadsheet (#130)](https://github.com/DatumLex/datumlex-core/issues/130) | As a researcher or legal operations professional, I want to download the filtered evidence and metadata as a spreadsheet, so that I can audit and continue analysis outside the platform. | Should Have | Sprint 3 | 5 |
| [US-39 — Generate Grounded Legal Analysis Narratives (#133)](https://github.com/DatumLex/datumlex-core/issues/133) | As a litigating lawyer, I want to generate a cited narrative from the selected research, so that I can evaluate appeal or settlement strategy without manually summarizing every result. | Should Have | Sprint 3 | 13 |
| [US-40 — Add Consumer Law Analytics (#137)](https://github.com/DatumLex/datumlex-core/issues/137) | As a lawyer or judicial advisor, I want to analyze Consumer Law outcomes and theses, so that I can use DatumLex on a high-volume professional practice area. | Should Have | Sprint 3 | 8 |
| [US-41 — Add Contracts Analytics (#140)](https://github.com/DatumLex/datumlex-core/issues/140) | As a lawyer or judicial advisor, I want to analyze contract disputes, outcomes, and theses, so that I can compare contractual legal reasoning using traceable evidence. | Should Have | Sprint 3 | 8 |
| [US-42 — Optimize Professional Research Workflows (#143)](https://github.com/DatumLex/datumlex-core/issues/143) | As a lawyer, magistrate, or judicial advisor, I want to move from a question to evidence, comparison, and a reviewable report efficiently, so that DatumLex supports real legal decision-making and client communication. | Could Have | Sprint 3 | 5 |

## Gaps and maintenance

- **US-23 / #74:** Priority is **Should Have** for the consolidated API reference;
  versioned endpoint contracts remain necessary for integration. Sprint remains
  blank in the Project; the issue explicitly specifies Sprint 1.
- **G1/G2:** the latest client request and US-14's replacement of the older G1/G2
  chart need reconciliation. See the [alignment record](../product/client-alignment.md#reconciliation-items-identified-on-september-15).
- **NLP source text:** US-43 / [#161](https://github.com/DatumLex/datumlex-core/issues/161)
  now covers TJDFT text access/ingestion. STJ text is covered by US-28. Actual
  access and coverage still require execution evidence.
- **Sprint 2 readiness (October 7 snapshot):** all 45 planned items were Backlog
  and unassigned. Start/completion dependencies are explicit; owners, individual
  task dates, capacity, new estimates and re-estimation of changed scope require
  team planning within the confirmed October 5–25 execution window.
- Numeric estimates now support refinement, but historical velocity and sprint
  capacity are not established by this sizing exercise. Sprint 1's deadline is
  September 27; Sprint 2 delivery is October 25 and Sprint 3 delivery is November 22.

When approved scope, priority, or planned delivery changes, update the Project and
refresh this dated catalog through a reviewed PR. Preserve release snapshots for
historical comparison. Do not copy task priorities into stories or infer completion
from elapsed dates. The October 7 scope refinement moves PDF and its tasks to
Sprint 2, adds the
missing text/filter/release work, and revises affected acceptance criteria and
dependencies. That refinement preserved status, assignees, dates and existing
estimates. The October 14 update records the official sprint/review calendar;
individual task scheduling and completion still require separate evidence.
