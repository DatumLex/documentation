# 📚 DatumLex — Documentation

Central documentation repository for **DatumLex** — an analytical platform (Data Warehouse + Web Dashboard) for consolidating and analyzing judicial decisions, jurisprudence, and academic doctrines.

> 🌐 Production demo history: [datumlex-core.vercel.app](https://datumlex-core.vercel.app/) *(Vercel frontend remains hosted; the Railway backend/PostgreSQL instance used during Sprint 3 Review on Nov 23 and the Solutions Fair on Dec 3 was decommissioned afterward to avoid cloud charges — see Sprint 4 controlled CD in [devops/continuous-deployment.md](devops/continuous-deployment.md))*
> 💻 Source code: [datumlex-core](https://github.com/DatumLex/datumlex-core)
> 🧭 Sprint 4 DevOps & Req Track: [Req Track (US-38 / #209)](devops/req-track.md) · [CI & SLA](devops/continuous-integration.md) · [Unit Tests](devops/test-units.md) · [CD & Health](devops/continuous-deployment.md)
> 📄 Architecture, Scalability, Costs & 36-Month Support Proposal (v3.0 PDF): [DatumLex_Plano_Arquitetura_Escalabilidade_Custos_Suporte_v3.pdf](presentation/DatumLex_Plano_Arquitetura_Escalabilidade_Custos_Suporte_v3.pdf)
> 📋 Board / Backlog: [GitHub Project](https://github.com/orgs/DatumLex/projects/1/views/9?visibleFields=%5B%22Title%22%2C411889410%2C411889512%2C%22Assignees%22%2C%22Status%22%2C%22Sub-issues+progress%22%5D)
> 🎯 Client features: [Product Backlog](#product-backlog)
> 📅 Calendar: [official academic dates](product/product-roadmap.md#academic-calendar) — Sprints 1–3 delivered; Solutions Fair **December 3, 2026**; Sprint 4 DevOps validation **December 2026**.
> 📌 Delivery snapshots: [Sprint 2 plan](agile/sprint-2-plan.md) · [Sprint 3 & Solutions Fair delivery](agile/sprint-3-delivery.md) · [Sprint 4 Req Track](devops/req-track.md)

---

## 🏢 About the Project

DatumLex is a legal intelligence platform designed to support more informed and
consistent decision-making. It brings together judicial decisions,
jurisprudence, and other official legal data that are often spread across
different sources, then organizes them into information that can be explored
through a web dashboard.

The product helps legal professionals and decision-makers identify patterns,
compare outcomes, and understand relevant judicial context more efficiently.
Rather than replacing professional legal judgment, DatumLex is intended to
provide reliable, structured evidence that supports analysis and decision-making.

<img width="998" height="936" alt="image" src="https://github.com/user-attachments/assets/cbe63a1a-bc11-4435-b95b-912b1a55d027" />


### Product goals

- Consolidate official judicial data into a structured analytical repository.
- Make legal information easier to search, filter, compare, and interpret.
- Surface indicators and trends that support evidence-based legal analysis.
- Reduce the time spent gathering information from disconnected sources.

| | |
|---|---|
| **Institution** | Fatec SJC — Database, 5th semester (evening) |
| **Team** | LegacyTech |
| **Academic Partner** | Xertica (Juan Hassam, Gerson Rolim) |
| **Professors / Evaluators** | Eduardo Sakaue, Juliana Pasquini |
| **Stack (`main` + Sprint 4 DevOps)** | Python 3.13 / Django 5.2, React 19 / Vite 8, PostgreSQL (DW + Corpus), lexical & curated NLP v2, Google Gemini RAG, two-stage Linux CI (GitHub Actions, Ruff, ESLint), and gated Render CD (`devops/continuous-deployment.md`). *Solutions Fair branch (`fix/recover-datumlex-delivery`, PR `#208`, PDF v3.0):* added `spaCy 3.8` + `scikit-learn 1.9` TF-IDF, Vercel + Railway demo topology (Railway shut down post-Fair), and SonarCloud. |
| **Delivered Dataset** | **Sprint 3 Review (`main`, Nov 23):** ~28k official records across 9 courts (`13,594` DataJud, `11,403` jurisprudence, `2,771` precedents, `142` doctrines), `248` lexical precedent links, and `8` curated decisions / `24` literal NLP evidences. **Solutions Fair expansion (Nov 25, PDF v3.0):** `32,000+` records (~75 MB) and `46` curated decisions / `135` literal evidences. |

## 👥 Team

| Name | Role | GitHub | LinkedIn |
|---|---|---|---|
| Pedro Mattos | Product Owner (P.O.) | [pedromattos11](https://github.com/pedromattos11) | |
| Ed Wilson | Scrum Master | [EdWilsonsj](https://github.com/EdWilsonsj) | |
| Abimael Souza | Developer | [Bima0195](https://github.com/Bima0195) | |
| Johnatan Coelho | Developer | [JohnatanCoelho](https://github.com/JohnatanCoelho) | |

> *Historical team note:* Diego Vitvicki (QA) and Thiago Chaves (Developer) participated in earlier sprints; their past commits and governance records remain preserved in Git history and [agile/strike-register.md](agile/strike-register.md). QA and review responsibilities are shared across the active team.

---

## 🗂️ Repository Structure

```
documentation/
├── agile/          → agile management, backlog, sprints
├── architecture/   → data modeling and ETL
├── devops/         → Sprint 4 DevOps: Req Track, CI/SLA, unit tests, and CD
├── development/    → development, review, QA, and delivery workflow
├── design/         → visual identity and prototypes
├── product/        → product vision, audiences, roadmap, and references
└── presentation/   → official deliverables for evaluators
```

## 🔗 Documentation Index

### DevOps & Requirements Traceability (Sprint 4)
- [Req Track — Rastreabilidade de Requisitos (US-38 / #209)](devops/req-track.md)
- [Integração Contínua (CI) e Monitoramento de SLA](devops/continuous-integration.md)
- [Testes Unitários (Estratégia e Padrão AAA)](devops/test-units.md)
- [Deploy Contínuo (CD) e Saúde da API](devops/continuous-deployment.md)

### Agile / Scrum
- [Agile folder overview](agile/README.md)
- [User Stories, Priorities, and Planned Sprints](agile/user-stories.md)
- [Sprint 2 Plan and Assignment Agenda](agile/sprint-2-plan.md)
- [Sprint 3 & Solutions Fair Delivery Snapshot](agile/sprint-3-delivery.md)
- [MoSCoW and Planning Poker Guide](agile/moscow-and-planning-poker.md)
- [Planning Poker, Estimate, and Prioritization](agile/estimation-and-prioritization.md)
- [Agile Glossary (Epics, User Stories, Tasks)](agile/glossary.md)
- [Backlog / Board (GitHub Project)](https://github.com/orgs/DatumLex/projects/1/views/9?visibleFields=%5B%22Title%22%2C411889410%2C411889512%2C%22Assignees%22%2C%22Status%22%2C%22Sub-issues+progress%22%5D)
- [Definition of Ready](agile/definition-of-ready.md)
- [Definition of Done](agile/definition-of-done.md)
- [Product Owner Guide](agile/product-owner-guide.md)
- [Scrum Master Guide](agile/scrum-master-guide.md)
- [Team Permanence Rule](agile/team-permanence-rule.md)
- [Strike Register](agile/strike-register.md)

### Development
- [Development folder overview](development/README.md)
- [Developer Guide](development/developer-guide.md)
- [End-to-End Development Process](development/development-process.md)
- [Commit Standards](development/commit-standards.md)
- [Branch Standards](development/branch-standards.md)
- [QA Guide](development/qa-guide.md)

### Product
- [Product folder overview](product/README.md)
- [Product Vision](product/product-vision.md)
- [Client Alignment and Scope Decisions](product/client-alignment.md)
- [Personas and Primary Audiences](product/personas.md)
- [Product Roadmap](product/product-roadmap.md)
- [Market References](product/market-references.md)

### Architecture & Data
- [Technology Stack and Rationale](architecture/technology-stack.md)
- [Cloud Hosting, Multi-Sphere Scalability & 36-Month FinOps Costs](architecture/hosting-and-scalability.md)
- [Architecture folder overview](architecture/README.md)
- [Dimensional Models](architecture/dimensional-model.md)
- [Data Dictionary](architecture/data-dictionary.md)
- [ETL Overview](architecture/etl-overview.md) and [ETL Operations](architecture/etl-operations.md)

### Design
- [Design folder overview](design/README.md)
- [Design Standards Guide](design/datumlex-design-guide.pdf)
- [Minimal Logo](design/datumlex-logo-minimalist.jpg)
- [Horizontal Logo](design/datumlex-logo-horizontal.jpg)

### Academic Deliverables
- [Presentation folder overview](presentation/README.md)
- [Architecture, Scalability, Costs & 36-Month Support Proposal (v3.0 PDF)](presentation/DatumLex_Plano_Arquitetura_Escalabilidade_Custos_Suporte_v3.pdf)
- [Sprint 1 presentation (Google Slides)](https://docs.google.com/presentation/d/15ZrHGEJONJXZg2ENUoq1YoI8AjIF6A7Wol1-tTPDVHM/edit?usp=sharing)

---

## 📌 About the Challenge

Legal professionals currently combine fragmented court portals and long lists of
decisions manually. DatumLex turns approved public judicial data into traceable
indicators, comparisons, and thesis evidence for legal strategy and client
communication. One shared dashboard serves lawyers, magistrates, and advisors;
student/exam features and case/deadline management are outside this delivery plan.
The [client alignment record](product/client-alignment.md) explains the decisions
from August 31 through September 25, 2026, including Sprint 2 PDF/NLP feedback
and multiselect filters. Those planning changes were reconciled on October 7, and
the full planned-vs-delivered reconciliation across Sprints 1–4 — including
pivots (such as BDJur → Pangea/BNP and Senado RIL, plus administrative RBAC by
court while keeping a single shared analytical dashboard) — is documented in
[devops/req-track.md](devops/req-track.md#4-evolu%C3%A7%C3%A3o-do-mvp--planejado-vs-realizado-sprints-1-a-4)
and [agile/user-stories.md](agile/user-stories.md).

## Product Backlog

These user stories describe DatumLex's functions and their value to lawyers,
magistrates, and judicial advisors, based on the
[client direction](product/client-alignment.md) and [roadmap](product/product-roadmap.md).
The **US** IDs below identify this product backlog. Its numbering and priorities
are independent of the implementation stories in the GitHub Project; consult the
[implementation catalog](agile/user-stories.md) for engineering work.

The table uses **MoSCoW**, a prioritization technique, for the product delivered
across **Sprints 1–3**. It is ordered by **Must Have → Should Have → Could Have**;
excluded capabilities are recorded under **Won't Have this time** below.
The planned sprint remains the target increment. A release-level Must Have does
not have to be implemented in Sprint 1.

| ID | MoSCoW priority | User story | Estimate (SP) | Planned sprint |
|---|---|---|---|---|
| US-01 | Must Have | As a legal professional, I want to open one shared dashboard by link and explore real TJDFT Civil Liability data from 2023 onward, so that I can research the agreed scope in one place. | 13 | Sprint 1 |
| US-02 | Must Have | As a legal professional, I want to filter the analysis by period and appeal outcome while seeing the fixed court and subject, so that the indicators reflect the scope I am researching. | 5 | Sprint 1 |
| US-03 | Must Have | As a lawyer or judicial advisor, I want to see analyzed appeal counts and evidenced granted/denied indicators, including the grant rate, so that I can understand historical merits within the selected scope. | 8 | Sprint 1 |
| US-04 | Must Have | As a legal professional, I want to compare granted and denied appeals in a chart, so that I can interpret the distribution of evidenced outcomes at a glance. | 5 | Sprint 1 |
| US-06 | Must Have | As a legal professional, I want to see the source, update date, calculation method, denominator, and coverage of the indicators, so that I can interpret and cite them in context. | 5 | Sprint 1 |
| US-07 | Must Have | As a legal professional, I want unknown outcomes, unavailable data, empty results, and loading errors to be clearly identified, so that I do not mistake missing evidence for a denied appeal or a real zero. | 5 | Sprint 1 |
| US-08 | Must Have | As a lawyer or magistrate, I want to consult relevant STJ jurisprudence and precedents alongside TJDFT analysis, so that I can examine the superior-court context for the legal issue. | 8 | Sprint 2 |
| US-09 | Must Have | As a lawyer or magistrate, I want to find related open doctrine from BDJur and other approved sources with attribution and source links, so that I can connect the observed decisions to legal scholarship. | 8 | Sprint 2 |
| US-10 | Must Have | As a legal professional, I want to navigate from an analytical result to related TJDFT, STJ, precedent, and doctrine records and understand why they were linked, so that I can audit the evidence. | 13 | Sprint 2 |
| US-11 | Must Have | As a litigating lawyer, I want to inspect extracted theses and grounds associated with outcomes, with supporting passages, confidence, and review information, so that I can verify the legal reasoning behind the numbers. | 21 | Sprint 2 |
| US-12 | Must Have | As a lawyer or judicial advisor, I want to see how TJDFT decisions adhere to relevant STJ precedents, with methodology and supporting decisions, so that I can assess alignment with superior-court guidance. | 13 | Sprint 2 |
| US-15 | Must Have | As a lawyer, I want to export the selected analysis as a formatted PDF with filters, indicators, charts, supporting excerpts, direct source links, counting unit, coverage, NLP criteria, and update date, so that I can present reproducible evidence in an opinion or client meeting. | 8 | Sprint 2 |
| US-21 | Must Have | As a legal professional, I want to select multiple courts, outcomes and legal sources in the shared dashboard, so that I can compare TJDFT alone or TJDFT + STJ and export the same analytical context. | Pending | Sprint 2 |
| US-05 | Should Have | As a lawyer or magistrate, I want to compare first- and second-instance merit results where evidence supports the comparison, so that I can distinguish initial judgments from appeal outcomes. | 13 | Sprint 1 — alignment pending* |
| US-13 | Should Have | As a lawyer or magistrate, I want to compare how chambers or panels treat the same thesis, with comparable samples and limitations, so that I can identify evidenced divergences in legal understanding. | 8 | Sprint 2 |
| US-16 | Should Have | As a legal operations professional, I want to export filtered evidence and analytical metadata to XLSX, so that I can audit and continue the research in a spreadsheet. | 5 | Sprint 3 |
| US-17 | Should Have | As a litigating lawyer, I want an AI-assisted narrative grounded in the selected indicators and retrieved decisions, with citations and my review before export, so that I can support strategy discussions and explain findings to clients. | 13 | Sprint 3 |
| US-18 | Should Have | As a lawyer or judicial advisor, I want to analyze Consumer Law outcomes and theses using the same traceable analytics, so that I can investigate this additional practice area. | 8 | Sprint 3 |
| US-19 | Should Have | As a lawyer or judicial advisor, I want to analyze contractual disputes, outcomes, and theses using the same traceable analytics, so that I can compare legal reasoning in Contracts. | 8 | Sprint 3 |
| US-14 | Could Have | As a legal professional, I want to explore how outcomes and theses evolve over time, with coverage and methodology changes explained, so that I can identify historical trends. | 8 | Sprint 2 |
| US-20 | Could Have | As a lawyer, magistrate, or judicial advisor, I want fewer repeated steps and clearer transitions between filters, evidence, and report review, so that recurring research is more convenient. | 5 | Sprint 3 |

### MoSCoW criteria

| Priority | Delivery decision |
|---|---|
| Must Have | Required for a viable, trustworthy release. Without it, the minimum product goal is not met. |
| Should Have | Important and planned, but a workable temporary alternative exists. Defer only through an explicit scope decision. |
| Could Have | Useful enhancement with a smaller impact if deferred; the first scope to reconsider when capacity is tight. |
| Won't Have this time | Explicitly excluded from Sprints 1–3; no delivery sprint is assigned. This is not a promise of a future feature. |

Source: [Agile Business Consortium — MoSCoW prioritization](https://www.agilebusiness.org/resource/what-is-moscow-prioritization/).

### Planning Poker criteria

**MoSCoW defines delivery importance; Planning Poker estimates relative effort.**
The **Estimate (SP)** column records relative effort for each product user story
using the Fibonacci scale adopted for Planning Poker.
SP means story points and includes complexity, uncertainty, and the work needed
to meet the Definition of Done. Points are not hours or a delivery guarantee.

| Scale or state | How to use it |
|---|---|
| 1, 2, 3, 5, 8 | Compare increasing effort with reference stories agreed by the team. |
| 13 | Discuss splitting the story into smaller useful outcomes. |
| 21 | Coarse estimate for refinement; split before selecting it for a sprint. |
| Pending | Team estimation has not been recorded. It does not mean zero effort. |

The PO clarifies the story and acceptance criteria. Delivery contributors choose
cards privately, reveal them together, discuss differences, and vote again until
they agree. Record the result and session evidence; a proposed number is not team
consensus. Use `?` in discussion when more information is needed and keep the
estimate pending. MoSCoW categories do not determine point values.

The table contains **20 adopted planning estimates**, recorded on 2026-09-17
using story scope, complexity, uncertainty, and applicable quality work. See the
[estimation basis](agile/estimation-and-prioritization.md#adopted-planning-estimates).
These values are a planning decision, not evidence of a past voting session.
The October 7 refinement adds US-21 with a pending estimate and brings PDF
US-15 into Sprint 2. Revalidate affected scope with the team; no new consensus
estimate is implied. Implementation US-43–US-45 are separate engineering stories.
US-05 still requires G1/G2 alignment; US-11 is a coarse product estimate whose
implementation is split across extraction, human validation, and explainability.
See the [MoSCoW and Planning Poker guide](agile/moscow-and-planning-poker.md) for
examples, responsibilities, and recording rules, and the
[Planning Poker reference](https://www.mountaingoatsoftware.com/agile/story-points/planning-poker).

### How this applies to DatumLex

- **Must Have:** the shared real-data dashboard, filters, initial merit metrics
  and outcome chart, transparent evidence, STJ/open-doctrine integration,
  explainable theses, precedent adherence, and reproducible PDF reporting deliver
  the core client value. US-04's chart is part of the visual analytics baseline
  and supports the charts required in US-15's PDF.
- **Should Have:** G1/G2 comparison, chamber/panel divergence, XLSX, AI-assisted
  narratives, and Consumer Law/Contracts expansion add substantial value. The
  core appeal analysis remains useful while G1/G2 is reconciled; professionals
  can inspect source evidence and write their own narrative, and Civil Liability
  remains the initial subject. These alternatives involve a real loss of convenience
  or coverage, which is why these features remain planned.
- **Could Have:** US-14's temporal exploration and US-20's fewer repeated steps
  improve the experience after core outcome/thesis analysis works. Essential
  navigation, accessibility, source dates, evidence, and human review remain required.

The GitHub Project now uses the same **Must Have, Should Have, Could Have, and
Won't Have this time** options in its **Priority** field. The
[prioritization policy](agile/estimation-and-prioritization.md#priority-moscow)
maps implementation work by capability and dependency, not by matching US numbers.
Supporting documentation, environment standardization, and additional automation
can be Should Have when an equivalent temporary approach preserves the required
outcome. The October 7 refinement reconciles Sprint 2 scope and acceptance
criteria with the September 22/25 client feedback.
The PO and team review capacity and dependencies at refinement; any change to an
agreed client delivery must be explicitly reconciled. Required tests, privacy,
provenance, and quality criteria apply to every delivered feature. A Must Have
must include its necessary dependencies in the protected scope.

Review the balance using **estimated effort**, not the number of rows. Thirteen
Must Have stories out of twenty-one do not establish the mandatory share of effort.
Compare the adopted estimates with team availability and observed delivery
capacity, leaving room for uncertainty; if the protected scope does not fit,
renegotiate or split scope.

### Won't Have this time — Sprints 1–3

| Capability outside this delivery | Reason |
|---|---|
| Student learning paths, OAB or competitive-exam preparation | The agreed audience is lawyers, magistrates, and judicial advisors. |
| Case management, deadlines, and electronic filing | The product focuses on legal analytics and research. |
| Separate portals or role-specific dashboards for each professional profile | A single shared analytical dashboard meets the agreed UX; administrative authentication/RBAC (`Master / Admin / Padrão`) by court was added as a security and governance control without splitting the analytical experience. |

Guaranteed case-outcome prediction and replacing professional legal judgment
remain outside the product's purpose, not features deferred to a later sprint.

\* **US-05:** the latest client expectation is a Sprint 1 G1/G2 merit comparison.
Its metric, source feasibility, and chart acceptance criteria still need
[G1/G2 reconciliation](product/client-alignment.md#reconciliation-items-identified-on-september-15).
A second-instance record alone does not establish a linked appeal, reversal, or success.

Sprint 1 uses **DataJud only**. STJ, precedents, and approved open doctrine enter in
Sprint 2, together with dynamic multiselect filters and PDF. XLSX, cited
narratives, new subjects, and professional refinements enter in Sprint 3.
Source access and reuse rights must be validated. Missing
evidence stays **unknown/unavailable**, and historical patterns do not guarantee
future outcomes.

Operational story estimates remain in the Project's **`Estimate`** field.
README product estimates support refinement and do not add a second velocity
total. Because the two story catalogs have independent IDs and scopes, do not
copy points by US number or add their totals together; see the
[mapping and counting rules](agile/moscow-and-planning-poker.md#keep-the-readme-and-project-consistent).

## 📈 Sprint Objectives

The [official academic calendar](product/product-roadmap.md#academic-calendar),
confirmed on October 14, 2026, sets these inclusive execution and review windows:

| Sprint | Execution | Delivery | Review / Planning |
|---|---|---|---|
| 1 | September 7–27, 2026 | September 27 | September 28–October 2 |
| 2 | October 5–25, 2026 | October 25 | October 26–30 |
| 3 | November 2–22, 2026 | November 22 | November 23–27 (Review) |

Solutions Fair: **December 3**. TG presentations: **December 7–11**.
Classes end: **December 14, 2026**. Review weeks do not extend delivery deadlines.

### Sprint 1 — A deployed merit analytics foundation

Deliver a real DataJud → ETL → PostgreSQL Data Warehouse → API → dashboard
pipeline for TJDFT Civil Liability records from 2023 onward. Include an initial
evidenced merit indicator for appeal outcomes and the latest requested G1/G2
results where supported by source evidence and reconciled contracts; volume alone
is insufficient. DataJud is the only source. Deliver reviewed models and dictionary,
stack/scope rationale, API documentation, automated tests, static analysis, and a
deployment originally planned as Vercel frontend with Railway backend/database.
Current hosting must be reconciled with the September 22 constraint and deployed
evidence in [#169](https://github.com/DatumLex/datumlex-core/issues/169). This is the first usable increment,
not the full product MVP. Delivery is planned for **September 27, 2026**.

### Sprint 2 — Explainable intelligence across legal sources

Execution: **October 5–25, 2026**. Delivery: **October 25**.
Sprint 2 Review / Sprint 3 Planning: **October 26–30**.

Deepen Civil Liability analysis with real TJDFT decision text, STJ jurisprudence
and precedents, and an initial approved BDJur doctrine corpus. Preserve source
rights, provenance and actual coverage. Extract theses and grounds with exact
supporting passages; validate NLP through a human-reviewed benchmark and agreed
quality thresholds. Show explainable rankings and **Ver fontes** evidence cards.

Deliver methodology-backed adherence, with possible divergence (Should Have)
and temporal exploration (Could Have) reviewed against team capacity. Add dynamic
multiselect filters for courts, outcomes and legal sources: TJDFT alone and
TJDFT + STJ must work in the same dashboard. Export the captured analysis to
**PDF in Sprint 2**, including clickable original-source links, coverage, counting
unit, NLP criteria and limitations. Reconcile source records, API, dashboard and
PDF in a deployed increment. See the [Sprint 2 plan](agile/sprint-2-plan.md) for all stories, tasks,
dependencies and the team planning agenda.

### Sprint 3 — Exports, grounded narratives and expanded subjects

Deliver XLSX exports and grounded, cited narrative drafts that users review
before export, reusing the Sprint 2 PDF and analytical context. Extend validated
analytics to Consumer Law and Contracts and improve professional workflows.
The final product must explain evidenced theses behind outcomes using the
cross-source/NLP foundation. Delivery is due **November 22, 2026**, following the
**November 2–22** execution window and **October 26–30** Review / Planning period.

See the [roadmap](product/product-roadmap.md) for delivery evidence and the
[user-story catalog](agile/user-stories.md) for all 45 stories, current priorities,
and planned sprints. Planning Poker uses the numeric Project column **`Estimate`**
on user stories only, with **1, 2, 3, 5, 8, 13, 21** story points. Tasks and epics
are not scored; blank means not yet estimated. See the
[estimation and prioritization agreement](agile/estimation-and-prioritization.md).
