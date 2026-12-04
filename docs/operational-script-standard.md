# Operational script governance standard

Status: proposed addition to ITS-REVIEW-1; policy adoption, project compliance and enforcement require review. Source: the supplied *Operational Script Governance Policy.docx*, whose internal title is “Operational Script Governance Standard.” This Markdown version preserves its requirements and identifies implementation clarifications below.

## Purpose and scope

Apply engineering controls to scripts that interact with production environments, databases, APIs or infrastructure, preventing unintended mutations, service disruption and unverified changes. Each independent tool stays in its own project repository. The central repository supplies review standards, templates and references.

## Mandatory coding standards

| Control | Requirement | Review evidence |
| --- | --- | --- |
| Version control | Keep scripts in the designated Git repository. Production state changes must use reviewed, merged code; ad hoc scripts from local machines or unmerged branches are prohibited. | Repository, PR, reviewed candidate and exact merged artifact commit. |
| Report-only default | State-changing scripts default to `--dry-run` and require an explicit `--execute` flag for live execution. | Default-mode and explicit-mode tests proving no production writes, emails or webhooks during dry run. |
| Idempotency | Repeated execution must not create duplicates, corrupt state or fail on already-completed steps. | Repeat-run, already-completed and interrupted-run test results. |
| Change limit | Implement `--max-changes` with a conservative default; abort if the target count exceeds the expected threshold. | Default, zero, exact-limit and over-limit tests; approved execution threshold. |
| Defensive errors | Fail fast on unhandled errors and enforce network/API timeouts. Bash strict-mode flags are an example; Python and PowerShell need explicit error handling. | Error, timeout and partial-failure tests; documented exit behavior. |

The companion checklist also requires API rate-limit backoff. Bound retries and document uncertain outcomes so a retry cannot silently repeat a mutation.

## Seven sequential production gates

| Gate | Stage | Required evidence and decision |
| --- | --- | --- |
| 1 | Review and static analysis | PR reviewed for secrets and checklist completion, required reviews obtained and code merged to main. Apply the five-pillar governance, technical peer and distinct final CyberSecurity requirements. |
| 2 | Testing | Verify core logic, boundaries, malformed input and rollback using automated unit/integration tests where possible; attach documented manual test cases when automation is impractical. |
| 3 | Sandbox execution | Verify end-to-end in nonproduction with production-equivalent permissions and realistic data scale. Record runtime, memory and API consumption. |
| 4 | Production dry run | Generate a CSV/JSON manifest of intended CREATE/UPDATE/DELETE targets with zero production side effects. Preserve its identity/hash and evidence reference. |
| 5 | Pre-execution validation | Verify count and sample before/after differences against expectations. Confirm a usable point-in-time backup/snapshot. Record scope, credentials' role, threshold, execution window and CAB / TeamDynamix authorization. |
| 6 | Controlled execution | Run the exact merged commit in the approved window, with applicable canary batching and centralized logs. Record operator and timestamps. |
| 7 | Post-execution validation | Read-only reconciliation must show actual changes match the manifest. Monitor error rates, latency and queues for 15–30 minutes before closing the change ticket. |

The source orders these seven gates as above. Development tests may run earlier to support review; Gate 2 records the final artifact's verified test evidence. If testing or sandbox work changes code, return to review and renew approvals before proceeding. Merging code authorizes neither production reads nor production writes; use authorized access for the dry run and separate execution authorization for live changes.

## Incident and abort protocol

If execution takes longer than expected, increases errors or produces unexpected output during Gate 6 or 7:

1. Terminate execution immediately using the documented safe stop procedure (the source names Ctrl+C or process kill). Identify already-submitted or in-flight remote operations; stopping a process may not cancel them.
2. Preserve stdout, stderr and partial-state logs in the approved evidence system. Redact secrets before any public sharing; do not discard operational evidence.
3. Initiate the reviewed rollback or restore from the Gate 5 snapshot.
4. Record an incident review before reattempting execution.

## Implementation clarifications for review

These details adapt the supplied documents to the existing framework and require review alongside the standard:

- PowerShell or MDM interfaces may use documented equivalent parameters (for example, report-only by default and explicit `-Execute` / `-MaxChanges`). Equivalence must be proved by tests and accepted in the project review; an existing flag is not presumed equivalent.
- Build the complete, paginated target set and validate its count before mutations. A dry-run manifest may be written to an approved evidence location; “zero side effects” prohibits changes to managed production state and notification systems, not the requested evidence output.
- Bind execution to approved targets, intended operations, artifact and relevant configuration. If scope, state or manifest changes, stop and refresh the affected gates. Compare target identities and outcomes, not only counts.
- Missing safe-mode support in legacy code is a finding. Record owner and remediation; do not mark compliance because this template exists. No exemption or bypass is created here.
- An irreversible action needs an explicit recovery limitation and disposition by required reviewers/change authorities. It cannot be described as passing the snapshot/rollback gate without evidence.
- Code approvals cover the final reviewable commit. Record the merged commit and artifact hash separately; maintainers verify the merge has no unreviewed changes. Keep final decisions in PR/change-system records when editing an in-branch evidence file would change the candidate.

Use the [PR checklist](../templates/script-pr-checklist.md) during review and the [execution record](../templates/script-execution-record.md) for each run. All five pillars and additional impacted owners retain their existing review responsibilities; a checkbox is evidence tracking, not approval.
