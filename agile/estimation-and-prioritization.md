# Estimation and Prioritization — DatumLex

## Purpose and ownership

Separate product priority, relative effort, and execution readiness. The PO orders
the backlog; delivery contributors estimate together; the Scrum Master facilitates.
Neither priority nor points automatically changes status, assignee, dates, or Sprint.

## Project field: `Estimate`

| Property | Agreement |
|---|---|
| Exact name | `Estimate` (English field name; value in story points) |
| GitHub type | Number |
| Unit | Story points: relative effort, complexity, and uncertainty, including quality work |
| Allowed team scale | `1, 2, 3, 5, 8, 13, 21` |
| Default | Blank; never automatically zero |
| Applies to | User stories, including existing technical/enabler stories |
| Does not apply to | Child tasks or epics |
| Source of truth | [GitHub Project](https://github.com/orgs/DatumLex/projects/1) |

The existing numeric field is named **Estimate** and displayed in the
**Product Backlog** table, preserving its field identity and existing values.
Use **Estimate** for the field/value and **estimation** for the sizing process. Do not create another
points field or use `Size` as a competing points total. GitHub exposes fields to all
item types: story-only use is a team agreement, not a UI restriction. Number fields
support totals but do not enforce Fibonacci values; check the scale during refinement.

## README product estimates

The README combines MoSCoW priority, **Estimate (SP)**, and planned sprint for
client-facing stories. Its US IDs and scopes are independent of Project stories.
The current product values are adopted planning estimates under the policy below.
New unresolved estimates remain `Pending` until a planning decision is recorded.
Use the [MoSCoW and Planning Poker guide](moscow-and-planning-poker.md) to maintain
this view. Never copy estimates by matching US numbers or add the two views together;
sprint reporting counts unique selected Project stories only.

## Estimate stories once

Estimate the complete outcome: implementation, data work, tests, review,
documentation, integration, and applicable deployment. Tasks explain how that
outcome is delivered; scoring both levels duplicates effort. Epics group objectives
and may span sprints, so they receive no independent points.

Use task timeboxes or remaining-work notes in issue bodies when useful. Never enter
hours, dates, or task timeboxes into `Estimate`. Independent work needs a suitable
story/enabler before joining a story-point forecast. Where separate QA, modeling,
or infrastructure stories exist, agree boundaries so shared work is counted once;
feature stories still include their own validation and integration.

Points are not hours, individual performance targets, or delivery guarantees.
There is no fixed points-to-days conversion or link between Must Have priority and size.

## Planning Poker

1. The PO explains value, scope, acceptance criteria, and dependencies.
2. Delivery contributors, including QA/data/design as applicable, clarify the
   work to meet DoD. Distinguish effort from waiting for access or dependencies.
3. Establish small reference stories together and compare new work against them.
4. Each estimator privately chooses a card; everyone reveals simultaneously.
5. Discuss high and low estimates, assumptions, uncertainty, and omitted work.
6. Vote again until agreement. Do not silently average cards or call an assistant's
   or PO's assigned number team consensus.
7. Record the agreed number on the story and retain a short session record.

Use `?` during discussion for insufficient information; leave the numeric field
blank and record the question. Blank means **not yet estimated**, not zero effort.
Under this local policy, `13` triggers a splitting discussion and `21` is a coarse
refinement estimate to split before sprint selection. Neither is a calendar promise.
Research may use an explicit timebox while its answer remains unknown.

```markdown
## Planning Poker record
- Story and scope version: <issue / relevant change>
- Date and participants: <YYYY-MM-DD / delivery contributors>
- Reference stories: <links and points>
- Assumptions and uncertainties: <summary>
- Agreed Estimate: <1, 2, 3, 5, 8, 13, or 21; blank if unresolved>
- Split or follow-up: <links or none>
```

## Adopted planning estimates

The current values were adopted for project planning on **2026-09-17** at the
project representative's request. They size the documented story scope using the
Fibonacci scale, acceptance criteria, implementation complexity, uncertainty,
integration, review, and applicable quality work. This is a planning decision,
not a record of a past Planning Poker vote. Future collaborative refinement can
revise a value when assumptions or scope change.

The original **42 implementation stories** retain numeric planning values in the
Project and [story catalog](user-stories.md); the original **20 README product
stories** retain separate product-level estimates. The October 7 refinement adds
implementation US-43–US-45 and README US-21 with **pending** estimates, producing
45 implementation stories and 21 product stories. Re-estimate affected existing
Sprint 2 scope with the team; these values are not a new sprint commitment.
These two views overlap and must never be added together
or mapped solely by US number. Tasks and epics remain blank.

| Points | Reference scope for this planning set |
|---|---|
| 2 | Approved palette or asset organization with focused checks: implementation #27 and #29. |
| 3 | A bounded component, reference, or deployment using established contracts: #15, #18, #19, #74. |
| 5 | Several coordinated rules, setup steps, or interactions with validation: #5, #20, #25, #81. |
| 8 | A substantial pipeline, integration, test suite, or report: #10, #11, #84, #97, #127. |
| 13 | Cross-source reasoning or NLP with substantial uncertainty: #103, #107, #110, #117, #133. Discuss splitting. |
| 21 | A broad product capability requiring decomposition: README US-11 includes extraction, validation, and explainable results. Do not select it as one implementation story. |

Each number sizes that story's own deliverables and validation; prerequisite
stories are assumed available and are not charged again. Shared test harnesses
and independent system suites belong to #78/#81/#84; feature stories retain their
own correctness checks and integration. Reusing reports does not create extra points.

The earlier Sprint 2 estimates assumed approved, usable TJDFT/STJ text and an
approved doctrine source. US-43 now makes the TJDFT retrieval work explicit;
US-44 covers multiselect and US-45 integrated release validation. Check overlap
when estimating them: feature tests stay in each feature, while #170 reconciles
the complete increment rather than duplicating every unit suite.

Sprint 3 assumes the earlier source, NLP, and analytical foundation. Points account
for technical uncertainty, not calendar waiting time for access or reviewers.
README US-05's G1/G2 value is a coarse scope estimate; it does not resolve its
open acceptance alignment or establish readiness.

For started or completed Sprint 1 work, these are retrospective **full-scope**
estimates, not remaining effort, a pre-sprint baseline, or historical velocity.
No completion, capacity, or delivery guarantee follows from assigning points.
Keep status, priority, assignee, Sprint, Start, and End unchanged.

## Priority: MoSCoW

The GitHub Project's existing **Priority** single-select field uses **Must Have**,
**Should Have**, **Could Have**, and **Won't Have this time**, matching the
[README product backlog](../README.md#product-backlog). The delivery window is
Sprints 1–3; a Must Have does not necessarily belong in Sprint 1.

| Priority | Decision rule |
|---|---|
| Must Have | Required for the viable, trustworthy minimum delivery or an essential dependency of that outcome. |
| Should Have | Important and planned, with a workable temporary alternative. Deferral requires an explicit scope decision. |
| Could Have | Useful refinement with lower impact if deferred; reconsider first when capacity is tight. |
| Won't Have this time | Explicitly excluded from Sprints 1–3; no promise of later delivery. This is not a status. |

Match capabilities, acceptance criteria, and dependencies;
README and Project US IDs remain independent. A required task is protected with
its outcome. Supporting work with an equivalent temporary approach can have a
different priority, but its acceptance criteria cannot simply be skipped.

Applicable DoD remains mandatory. Safeguards for a Should Have feature remain
required whenever that feature is delivered; defer the capability as a whole if
necessary. Tests or security words in a task title do not by themselves promote
an optional feature to Must Have. Required academic deliverables remain planned.

Keep readiness separate: a blocked Must Have stays blocked, while a Ready Should
Have may start. Do not infer story priority from its highest child or make all
children Must Have because their epic includes a core outcome. Review the actual
dependency. Never change status, Sprint, dates, assignees, or estimates as a side
effect of priority refinement.

Apply a stricter dependency test before selecting Must Have: identify the minimum
outcome that would fail and check whether a practical alternative preserves it.
An important supporting task does not automatically inherit the parent's category.

- **Consolidated documentation:** existing versioned architecture decisions and
  endpoint contracts can support implementation while a unified reference is
  completed. Required stack, API, modeling, and dictionary deliverables still belong
  in the academic release; Should Have does not cancel that obligation.
- **Environment and execution automation:** documented setup and reproducible
  commands can support development and run automated suites/static analysis while
  broader local-service standardization and CI orchestration are completed. Existing
  required CI checks must still pass; no quality gate is disabled or waived.
- **Release evidence:** reuse the same verified deployment, reconciliation, and
  smoke results across issues. A concise checklist linking those results can serve
  the release while additional automation and artifact consolidation are completed.
  Tests, deployed checks, accessible behavior, and release evidence remain required.
- **Cross-source matching:** an initial bounded set of human-reviewed links can
  preserve the core evidence journey while deterministic candidate matching is
  developed. Retain identifiers, source evidence, reviewer, method, uncertainty,
  and coverage. Never present the bounded set as exhaustive or an unvalidated link
  as established legal correspondence.

These are temporary approaches to evaluate and validate, not claims that fallback
implementations already exist. Before deferring a supporting item, verify the
alternative satisfies every affected parent criterion and DoD. If it does not,
the dependency remains protected. A lower priority neither completes the issue
nor changes its acceptance criteria, planned sprint, or required release evidence.

There is no category quota. Discuss excessive protected scope using agreed effort
and available capacity, not row counts. Splitting one core capability into many
technical tasks increases the number of Must Have rows without adding client value.
If the minimum delivery does not fit, negotiate scope explicitly.

## Sprint planning and reporting

> **Sprint 4 operational note (December 2026):** For the six Sprint 4 DevOps/process tasks (`#209`–`#214`), the team added explicit **hour timeboxes** (`Estimated Hours`) in each issue body, aligned with Scrum task-breakdown practices. Any story-point reference noted inside those task bodies serves only as relative scope sizing for the technical delivery; the GitHub Project `Estimate` field remains reserved for User Stories so points are never double-counted.

- **Sprint** names planned delivery; **Start/End** describe execution dates. An
  epic is not a sprint even when its current Project field names one sprint.
- Sum unique selected stories only. Do not add child tasks or epic totals. Blank
  estimates make the forecast incomplete.
- Count points once when the integrated story meets DoD; no partial credit for
  finished tasks and no individual points ranking.
- Preserve the planning snapshot. Record scope changes and revised forecasts;
  do not inflate completed estimates to match actual effort.
- Plan from availability, dependencies, review, and integration. Thursday/Friday
  are strongest, Monday/Tuesday moderate, Wednesday should avoid execution
  commitments, and weekends support light work or contingency.
- The [official academic calendar](../product/product-roadmap.md#academic-calendar),
  confirmed October 14, sets Sprint 1 to **September 7–27**, Sprint 2 to
  **October 5–25**, and Sprint 3 to **November 2–22, 2026**. Delivery is due on
  the last day of each window.
- Review / Planning runs **September 28–October 2** and **October 26–30**;
  final Sprint Review runs **November 23–27**. These periods do not extend delivery.
- Sprint 1's historical internal replan began no earlier than **September 14**,
  concentrated modeling on **September 17–18** and integration/deploy on
  **September 24–25**, with little buffer. This was a task schedule, not a change
  to the official September 7 sprint start. Points do not remove this risk.
- Plan owners, task Start/End dates and capacity inside the confirmed windows;
  do not infer execution dates or completed work from story counts.

## References

The scale and story-only rule are DatumLex agreements. Planning Poker is
collaborative estimation, not a mandatory Scrum technique.

- [Mountain Goat Software — Planning Poker](https://www.mountaingoatsoftware.com/agile/story-points/planning-poker)
- [Mountain Goat Software — Fibonacci estimation](https://www.mountaingoatsoftware.com/agile/why-the-fibonacci-sequence-works-well-for-estimating)
- [Definition of Ready](definition-of-ready.md)
- [Definition of Done](definition-of-done.md)
- [Roadmap](../product/product-roadmap.md)
