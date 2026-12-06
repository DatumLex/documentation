# DatumLex — Continuous Deployment (CD) | Sprint 4

Status: proposed implementation; deployment history has not yet been audited.

## Deployment diagnosis (pending)

Investigate Render deployment history and other environments used, where applicable. For each release, collect the environment, commit, date, trigger, CI result, deployment result, smoke tests, incidents, and recovery records. Verify whether the deployed version matches the validated version. No historical Render audit has been completed in this documentation; manual deployment, publication without tests, and downtime are risks to investigate, not established failures.

## Objective

Automatically deploy only CI-approved versions of main to the agreed environment, maintaining traceability, post-deployment validation, and recovery.

## Preconditions

- Audit deployment history for Sprints 1–3 and record gaps.
- Confirm Render services, frontend/backend, database, target environment, permissions, current auto-deploy configuration, and build/start commands.
- Confirm infrastructure requirements and migration/backup strategy with the responsible stakeholders.
- Choose a single deployment mechanism to avoid parallel deployment paths that bypass CI.

## Proposed workflow

```mermaid
flowchart TD
    A[Push to main] --> B[Commit Build and Secondary Build]
    B -->|Failure| C[No deployment; notify team]
    B -->|Success| D[Deploy validated SHA to Render]
    D --> E[Wait for deployment result]
    E -->|Failure| F[Record incident and recover]
    E -->|Success| G[Health check and smoke tests]
    G -->|Failure| F
    G -->|Success| H[Record release and evidence]
```

## Proposed implementation

1. Integrate GitHub Actions with Render through a supported mechanism that deploys the approved SHA (confirm API, permissions, and actual services). If Render offers auto-deploy conditioned on checks, evaluate whether it guarantees the required checks and correct version; do not combine two triggers.
2. Deploy only after both CI stages succeed on a push to main. Do not deploy from PRs or manual runs without an explicit policy.
3. Store tokens and credentials in GitHub Secrets with least privilege; never log their values.
4. Serialize deployments per environment and prevent an older run from overwriting a newer version.
5. Record the previous version, approved SHA, affected services, deployment IDs, and results. Confirm that the deployed version matches the validated SHA.
6. Apply migrations in a controlled manner, with backups and a recovery plan appropriate to the environment; do not assume reverting code also reverts the database.
7. Wait for actual deployment completion; an accepted API request does not mean deployment has completed.
8. Run a health check (the `/api/health/` route identified earlier; confirm it in the current version) and frontend/API smoke tests, including filters and applicable exports, without modifying real data.

## Failure handling

| Situation | Action |
|---|---|
| Main CI fails | Do not start deployment. Notify the team. |
| Build/deployment fails | Record logs and status; confirm whether the previous version remains active. |
| Health check or smoke test fails | Do not consider delivery validated; notify the responsible owner and trigger the recovery procedure. |
| Migration fails | Assess database integrity and compatibility; apply the validated recovery plan. |
| Recovery | Redeploy the last healthy version when compatible, or fix forward; validate again. |

Test failures and recovery in an isolated or agreed staging environment; never deliberately cause downtime in the client's environment.

## Acceptance criteria

- Deployment does not occur when main CI fails.
- The approved version is automatically deployed and identified by its SHA.
- Health checks and smoke tests pass on the deployed version.
- Failures are recorded and notified; recovery is demonstrated in a safe environment.
- Evidence is linked to the issue and delivery.

## Limitations

Render history and current configuration have not been audited in this documentation. The integration method, staging availability, plan capabilities, and rollback mechanism must be confirmed. No deployment has been performed and no credentials have been configured by this document.

## Application to existing tasks

- #168: reference for increment validation and publication.
- #130 and #209: Excel export evidence and delivery traceability.
- #127: PDF export regression.

Use in Sprint 4 requires alignment with the PO; do not retrospectively change statuses.

## Practical CD scenarios

| ID | Procedure | Expected result | Evidence to attach |
|---|---|---|---|
| CD-01 | Simulate a main CI failure in a test environment. | Deployment does not run. | Log and skipped job. |
| CD-02 | Merge a valid, approved change. | Approved SHA is automatically deployed. | CI/CD runs and Render record. |
| CD-03 | Run health checks and smoke tests. | Deployed application meets expected behavior. | Test result and SHA. |
| CD-04 | Simulate a post-deployment failure in staging. | Incident recorded; recovery validated. | Logs, recovered version, and new smoke test. |

## Evaluation metrics

| Metric | Measurement | S1–S3 baseline | Initial S4 target |
|---|---|---|---|
| Deployment without approved CI | Deployments without evidence of successful CI for the same SHA / all deployments. | Investigate in Render. | Zero. |
| Deployment duration | Start until service is available and validated. | Investigate. | Measure and reduce if feasible. |
| Deployment failures | Failed deployments / all deployments; distinguish post-deployment failures. | Investigate. | Reduce. |
| Recovery | Time from incident to validated recovery. | Investigate. | Measure and reduce. |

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

- [DatumLex repository](https://github.com/DatumLex/datumlex-core)
- [Render](https://render.com/docs)
- [GitHub Actions](https://github.com/DatumLex/datumlex-core/actions)
