# Source documents and requirement coverage

Prepared 2026-12-03 from both supplied Word documents. Originals are preserved unchanged under [source-documents](./source-documents/). Markdown standards/checklists are adapted working copies for review; copying them does not prove formal adoption or project compliance.

| Source component | Repository representation |
| --- | --- |
| Policy section 1: purpose and scope | Operational standard purpose/scope. |
| Policy section 2: version control; prohibition of ad hoc production mutations | Standard coding-controls table; execution record locks merged commit and artifact. |
| Policy section 2: default dry run and explicit execute | Standard and PR checklist; execution Gate 4 records no-side-effect evidence. |
| Policy section 2: idempotency | Standard and repeat/interrupted-run PR checks. |
| Policy section 2: conservative max-changes circuit breaker | Standard; PR boundary tests; execution threshold. |
| Policy section 2: fail-fast and network/API timeouts | Standard, PR checklist and test evidence. |
| Policy section 3: all seven sequential gates | Standard gate table and separate PR/execution records. |
| Policy Gate 5: point-in-time backup/snapshot | Execution record requires snapshot, restore owner/method and limitations; explicitly retained even though the supplied checklist omits a separate backup checkbox. |
| Policy section 4: immediate termination, preserved logs, rollback/restore, incident review before retry | Standard abort protocol and execution incident section. |
| Checklist summary: ticket, environment, purpose and blast radius | PR and execution summary fields. |
| Checklist Gates 1–2: version control, secret scans, idempotency, error/timeout/backoff, max-changes, test cases | PR checklist, coding-controls table and tooling guidance. |
| Checklist Gate 3: end-to-end, exact production permissions/least privilege, performance | PR sandbox section and execution prerequisites. |
| Checklist Gates 4–5: zero effects, exact CREATE/UPDATE/DELETE manifest, count, 5–10 manual samples | Execution record and header-only CSV manifest. |
| Checklist Gates 6–7: merged artifact, applicable 1–5% canary, stdout/stderr/time/operator, read-only reconciliation, 15–30 minute health monitoring | Execution record Gates 6–7. |

## Clarifications added for this organization

Five-pillar routing, additional owners, final distinct CyberSecurity approval, immutable final-candidate reviews and CAB / TeamDynamix references come from the existing District framework. Language-equivalent flags require reviewed evidence; no unsupported legacy flag is assumed. Scope/identity reconciliation, protected evidence handling, small-set sample/canary handling, in-flight operations and final merge-artifact verification clarify how evidence is used. They are labeled as review additions, not attributed as verbatim source requirements.

The source orders merge/static review before final test evidence. Tests can run before review; later code changes require renewed review. Post-execution checks stay in a run record rather than a PR checklist that could falsely imply they were already completed.

## Files for reviewers

- [Operational standard](./operational-script-standard.md)
- [Script PR checklist](../templates/script-pr-checklist.md)
- [Execution record](../templates/script-execution-record.md)
- [Shikomi assessment](./shikomi-feature-assessment.md)
- [Adoption and enforcement limits](./review-tooling-adoption.md)

Original document hashes and extraction method are recorded in [source provenance](./source-documents/README.md).
