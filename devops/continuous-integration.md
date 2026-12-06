# DatumLex — Continuous Integration (CI) | Sprint 4

Status: proposed implementation; controls and scenarios have not yet been executed.

## Objective and method

Examine issues, PRs, CI runs, DoR/DoD documentation, and delivery records. Compare the defined process with what the evidence demonstrates. Do not confuse symptoms with causes or assign a failure to a sprint solely based on a PR date.

## GitHub findings

Reference inspection: December 6, 2026. PR duration is measured from opening, not from the beginning of development.

| Evidence | Finding | Impact / risk |
|---|---|---|
| [PR #181](https://github.com/DatumLex/datumlex-core/pull/181) | Open since October 23, with a conflict and no recorded review in the earlier inspection. | Delayed integration and potential rework. |
| [PR #208](https://github.com/DatumLex/datumlex-core/pull/208) | 125 files, 38 commits, +13,462/-695 lines; opened November 25. | More difficult review and failure diagnosis. |
| [PR #197](https://github.com/DatumLex/datumlex-core/pull/197) | Eight files, merged in 14 seconds, no recorded formal review. | Gap in independent review evidence. |
| [PR #198](https://github.com/DatumLex/datumlex-core/pull/198) and [#199](https://github.com/DatumLex/datumlex-core/pull/199) | No formal reviews recorded in the earlier inspection. | Inconsistent evidence of review policy compliance. |
| [PR #206](https://github.com/DatumLex/datumlex-core/pull/206) and [#207](https://github.com/DatumLex/datumlex-core/pull/207) | Opened November 22; checks passed that day, but neither was merged as of December 6. | Prolonged waiting time; exact cause requires confirmation. |
| [PR #203](https://github.com/DatumLex/datumlex-core/pull/203) | Tests initially failed and subsequently passed; review and merge were recorded. | Positive example of feedback and correction. |
| [Run 45687364924](https://github.com/DatumLex/datumlex-core/actions/runs/45687364924) | Tests and coverage failed on November 25 for PR #208; a subsequent run passed. | CI detected a failure before merge; this does not establish a production failure. |
| [US-38 #130](https://github.com/DatumLex/datumlex-core/issues/130), [#131](https://github.com/DatumLex/datumlex-core/issues/131), [#132](https://github.com/DatumLex/datumlex-core/issues/132) | Tasks closed, acceptance checklists unchecked, story still open. | Acceptance evidence gaps; not proof that tests were omitted. |
| [Task #209](https://github.com/DatumLex/datumlex-core/issues/209) | Opened December 4 at 21:41 BRT to investigate US-38 traceability. | Opportunity to demonstrate the workflow and record gaps. |

## Sprint-by-sprint audit

| Sprint | Available evidence | Remaining investigation |
|---|---|---|
| 1 | Documented DoR/DoD and client alignment; [US-23 #74](https://github.com/DatumLex/datumlex-core/issues/74) still open at inspection. | Validate the history of architectural decisions, source access, requirements, deliveries, and acceptance. |
| 2 | [#177](https://github.com/DatumLex/datumlex-core/issues/177) recorded failing tests, an unsuitable npm workflow, and dependency findings; [#168](https://github.com/DatumLex/datumlex-core/issues/168) remains open. | Reconcile test, release, and acceptance evidence and actual sprint boundaries. |
| 3 | US-38 and November PRs document review and acceptance evidence gaps; PR #208 declares a Sprint 3 delivery. | Confirm each PR's association with the sprint backlog, readiness criteria, review, and deployment. |

This classification is partial; dates and titles do not replace project board history.

## Causes to confirm

- Oversized tasks or unresolved dependencies.
- Reviews without consistent deadlines, ownership, or evidence.
- Failure to apply controls defined in the DoR and DoD.
- Lack of a frequent integration routine.
- Technical or architectural decisions insufficiently validated with the responsible stakeholders.

## Limitations

Detailed main branch protection rules, reviews outside GitHub, GitHub Projects-only cards, Scrum events, and external acceptance could not be confirmed. Branch count alone does not establish a failure. Missing recorded evidence does not prove that an activity did not occur. Discuss the findings with the team and PO before concluding root causes.

## Strategy

Correct the process before choosing tools. Reuse GitHub Actions and Render, already employed by the project, provided they satisfy the required controls.

| Problem / risk | Proposed action | Proposed owner | Expected evidence |
|---|---|---|---|
| Delayed integration | Split changes, aim for daily integration, and alert on overdue PRs. | Developers / CI | Merge history and alerts. |
| Large PRs | Flag excessive change volume and justify exceptions. | Team / CI | PR size report. |
| Inconsistent reviews | Require independent approval and mandatory checks. | Administrator / reviewers | Configuration and blocked merge attempt. |
| Delay after approval | Define review ownership and deadlines; use conditional auto-merge where appropriate. | Team / CI | Time from final satisfied requirement to merge. |
| Conflicts | Validate PRs against updated main; resolve or justify outstanding conflicts. | Developer / CI | Resolution record and checks. |
| DoR/DoD gaps | Record readiness, criteria, review, and evidence; prevent completion without applicable validation. | PO / team | Issue with verifiable records. |
| Risk of deploying an unvalidated version | Link deployment to successful CI on main. | CD / administrator | Matching validated and deployed SHAs. |
| Post-deployment risk | Health checks, smoke tests, and documented recovery. | CD / team | Validation and recovery logs. |

## Application to open work items

| Existing item | Proposed use |
|---|---|
| [#209](https://github.com/DatumLex/datumlex-core/issues/209) — Trace Requirements to Delivery | Demonstrate requirement → US-38 → task → code → test → delivery → acceptance. |
| [#130](https://github.com/DatumLex/datumlex-core/issues/130) — US-38, XLSX | Validate export, filters, and records; attach CI/CD evidence. |
| [#168](https://github.com/DatumLex/datumlex-core/issues/168) — US-45, validation and publication | Reference for release requirements and deployment evidence. |
| [#127](https://github.com/DatumLex/datumlex-core/issues/127) — US-37, PDF | Additional regression and smoke test scenario. |

These stories originally belong to Sprints 2 and 3. Their use in Sprint 4 requires alignment with the PO; do not retrospectively change historical status or scope. CI/CD must serve the whole repository, not just one story.

## CI objective

Reduce feedback time, encourage frequent integration, and ensure traceable technical checks before and after merge.

## Current baseline

The earlier repository inspection identified `testes.yml` and `reference-nlp-ci.yml`. They already run tests and integrity checks. Reuse them and avoid duplication. Confirm the current files and dependencies before editing.

## Proposed two-stage CI

| Commit Build | Secondary Build |
|---|---|
| Ruff and ESLint | Integration and regression tests |
| Python and JavaScript unit tests | Disposable PostgreSQL 17 and migrations |
| Frontend build | ETL, NLP, evidence integrity, and coverage |
| Fast feedback (initial target: up to 10 minutes) | In-depth validation with reproducible fixtures |

Secondary Build depends on successful Commit Build. Measure total duration; if sequential execution hinders daily integration, reconsider test distribution while preserving appropriate mandatory checks. Martin Fowler recommends fast feedback, not this specific configuration.

## Triggers and criteria

- PR targeting main: execute both stages and validate the integration candidate.
- Push to main: revalidate the integrated version.
- Mandatory check failure: block merge or deployment as applicable.
- Main failure: notify the team and prioritize correction or reversion.
- Independent review may run in parallel with tests; both are required for merge.

## Proposed configuration

```yaml
# Conceptual skeleton — not a complete executable workflow.
jobs:
  commit-build:
    runs-on: ubuntu-latest
    steps:
      # Reuse verified project commands.
  secondary-build:
    needs: commit-build
    runs-on: ubuntu-latest
    steps:
      # Configure PostgreSQL and run integration tests.
```

Review existing `main` protection and configure mandatory PRs, independent approval, required checks, and validation against updated main. Assess auto-merge and deletion of merged branches without affecting shared branches. Do not assume existing protection is absent: its details were not accessible.

## Monitoring

Collect PR duration, change size, review waiting time, merge frequency, conflicts, run duration, and run results through the GitHub API. Suggested initial alerts: PR open beyond one working day and changes exceeding 500 lines, subject to adjustment and justification; do not automatically block based on size or time.

## Evidence and acceptance

- Links to failed and successful runs in both stages.
- Merge attempt blocked by a pending check or review.
- Approved and merged PR linked to its issue.
- Successful CI on main with recorded SHA.
- Metrics collected and discussed by the team.

Do not use production credentials or data in automated tests. Record final commands, protection rules, and results after implementation; this document does not establish that the pipeline has been deployed.

## Practical CI scenarios

| ID | Procedure | Expected result | Evidence to attach |
|---|---|---|---|
| CI-01 | Introduce a controlled unit test failure in a test PR. | Commit Build fails; Secondary Build does not start; merge blocked. | Run link and PR checks. |
| CI-02 | Correct the previous failure. | Commit Build passes. | Corrective run and SHA. |
| CI-03 | Introduce an integration failure in an isolated branch that passes the first stage. | Secondary Build fails; merge blocked. | Test log and failed check. |
| CI-04 | Fix tests and attempt merge without independent approval. | Merge blocked by review rule. | PR state. |
| CI-05 | Obtain approval and satisfy required checks. | Merge authorized; main CI runs. | Review, merge, and run. |
| MON-01 | Use a historical overdue PR or controlled fixture. | Monitoring records delay and emits an alert. | Report or notification. |
| MON-02 | Evaluate a large or conflicting PR. | Monitoring records the occurrence. | Report and team decision. |
| TRACE-01 | Trace US-38 #130 and task #209. | Requirement, DoR, task, PR, tests, release, and acceptance are traceable; gaps are explicit. | Links and PO record. |

## Evaluation metrics

| Metric | Measurement | S1–S3 baseline | Initial S4 target |
|---|---|---|---|
| Integration frequency | Merges per working day per active developer; account for days without planned code changes. | Collect per sprint | Daily when integrable changes exist. |
| PR duration | Median and P90 from opening to merge; report open PRs separately. | Examples identified; collect full series. | Reduce. |
| PR size | Median and P90 of added + deleted lines and file count. | PR #208: 14,157 lines and 125 files; not an average. | Reduce and justify exceptions. |
| Merge without recorded review | Merges without recorded approval / all merges. | Cases #197, #198, #199; collect rate. | Zero where review is mandatory. |
| Conflicts | Conflicting PRs and resolution time; periodic snapshots. | #181 identified. | Reduce. |
| Commit Build duration | Start to finish; queue time recorded separately. | Collect. | Up to 10 minutes initially. |
| Traceability | Deliveries with required evidence / evaluated deliveries. | US-38 gaps. | Complete applicable evidence. |

## Evidence record per execution

```markdown
- Scenario / issue:
- Date and environment:
- SHA and PR:
- Expected result:
- Observed result:
- CI link:
- Deployment link:
- Smoke test evidence:
- Reviewer / applicable acceptance:
- Limitations and next action:
```

## Conclusion

Present at the retrospective: original failure, confirmed cause (or hypothesis), implemented control, execution evidence, before/after metric, and team decision. If the sample is insufficient to establish quantitative improvement, demonstrate control effectiveness and record measurement as pending.

## References

- [Martin Fowler — Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)
- [DoR](https://github.com/DatumLex/documentation/blob/main/agile/definition-of-ready.md)
- [DoD](https://github.com/DatumLex/documentation/blob/main/agile/definition-of-done.md)
