## Purpose, behavior and impact

Explain the problem, before/after behavior, affected users/products/support structures and why each changed section exists.

## Central governance and project records

Follow [District ITS governance](https://github.com/mcccd-IT-Operations/.github/blob/main/GOVERNANCE.md), [routing](https://github.com/mcccd-IT-Operations/.github/blob/main/docs/review-routing.md) and [code-note standards](https://github.com/mcccd-IT-Operations/.github/blob/main/docs/code-documentation.md).
Framework: ITS-REVIEW-1 (proposal; formal adoption and enforcement pending).
Project governance/adoption record:
Project routing/approval record:
Final candidate commit:
Author / change owner:

## Validation and recovery

Checks performed and results:
Authorized nonproduction/pilot evidence:
Checks not performed / known limitations:
Recovery, monitoring and support references:
Secrets/privacy review; restricted evidence references only in public discussions:

## Required routing and decisions

| Pillar | Representative | Required / acknowledged Not applicable and reason | Decision / evidence / commit / date |
| --- | --- | --- | --- |
| Infrastructure | Unassigned | Pending assessment | Pending |
| Development | Unassigned | Pending assessment | Pending |
| Business ERPs | Unassigned | Pending assessment | Pending |
| End Point Engineering | Unassigned | Pending assessment | Pending |
| CyberSecurity | Unassigned | Required for production-bound code | Pending |

Additional affected owners, required/advisory disposition and evidence:
Technical peer other than author:
Final CyberSecurity approver distinct from author and peer, after required reviews:
Maintainer verification and separate production authorization:

### Change authorization

CAB / TeamDynamix change number:

Missing approvals or unresolved routes can delay the project. Record blocker, owner, next action, follow-up and schedule impact. Silence is not approval. New changes require reassessment and final-commit approvals. Checklists/templates do not enforce GitHub merge rules.

## Operational script controls and execution handoff

Follow the [script PR checklist](https://github.com/mcccd-IT-Operations/.github/blob/main/templates/script-pr-checklist.md) and [seven-gate standard](https://github.com/mcccd-IT-Operations/.github/blob/main/docs/operational-script-standard.md). This guidance is proposed pending framework adoption; report actual compliance and gaps.

Change ticket / target environments / expected blast radius:
Default dry run and explicit execute / maximum-change threshold:
Idempotency / failure, timeout and backoff evidence:
Static/secret scans and tests (tool versions, results, candidate):
Sandbox permissions, realistic scale and performance evidence:
Version/changelog/download consistency:
Unimplemented controls, findings, owners and remediation:
Separate [execution record](https://github.com/mcccd-IT-Operations/.github/blob/main/templates/script-execution-record.md) location for production manifest, backup, CAB authorization, exact merged artifact, canary, logs and reconciliation:

Leave post-execution evidence pending until an authorized run occurs. For documentation-only changes, explain execution-gate applicability. These fields do not replace pillar approvals or production authorization.

