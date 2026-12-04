# Script execution and verification record

Status: NOT AUTHORIZED / NOT EXECUTED. Create a record for each run in the approved change/evidence system. Keep restricted manifests, target identifiers and logs outside public repositories; link access-controlled evidence. Source: supplied governance standard and execution checklist, with five-pillar/CAB integration.

## Identity and prerequisites

| Field | Value |
| --- | --- |
| Repository / reviewed PR / version | Pending |
| Final reviewed candidate commit | Pending |
| Merged main commit / executable artifact SHA-256 | Pending |
| Maintainer verification of merged artifact | Pending |
| Gates 1–3 evidence and decisions | Pending |
| Operator / execution owner | Pending |
| Target environment / tenant / account-role reference | Pending; no credentials |
| CAB / TeamDynamix change number and approval | Pending |
| Approved window / time zone | Pending |
| Approved scope / expected target count / max-changes | Pending |

## Gates 4 and 5: production dry run and validation

- [ ] The exact approved code defaults to report-only and produced zero production side effects, including no writes, emails or webhooks.
- [ ] CSV/JSON manifest lists exact CREATE/UPDATE/DELETE targets and intended changes. Record evidence reference, SHA-256, creation time, artifact/configuration identity and expected count.
- [ ] Count matches approved scope. Manually verify 5–10 sample records for before/after accuracy; if fewer exist, verify all and record the count.
- [ ] Point-in-time backup/snapshot is confirmed with evidence, restore method, owner and recovery limitations.
- [ ] Target state/scope remains valid; discrepancy requires refreshed manifest and validation before execution.
- [ ] Change authorization, window, execution threshold, monitoring owner and abort criteria are verified.

Manifest / count / sample evidence:

Backup / restore evidence and decision:

Approved command and nonsecret configuration references:

Validator / date / disposition:

## Gate 6: controlled execution

- [ ] Exact merged main commit and matching artifact hash were used; no local edits or unmerged code.
- [ ] Initial 1–5% canary batch succeeded before full execution where applicable. Record denominator, rounded count, success criteria and proceed decision; explain applicability for a small target set.
- [ ] Full stdout/stderr logs were archived with timestamps and operator identity, using secret-safe logging and approved storage.
- [ ] Actual changes, failures, skipped/already-completed targets and uncertain outcomes were recorded without uncontrolled retries.

Start/end time and zone / command / manifest identity:

Canary outcome / accountable proceed decision:

Log references / actual counts / partial failures:

## Gate 7: reconciliation and health

- [ ] Read-only verification confirms actual target identities, intended changes and modified count agree with the Gate 4 manifest; account for any approved canary in the total.
- [ ] Error rates, latency and queues remained healthy for 15–30 minutes; retain observations and monitoring evidence.
- [ ] Discrepancies, support impact and recovery actions are resolved or recorded as an incident before closing the change ticket.

Reconciliation / observation interval / evidence:

Verifier / outcome / closure authority / date:

## Abort or incident

Trigger and detection time:

Stop action / in-flight operations / affected scope:

Preserved stdout/stderr and partial-state evidence:

Rollback or snapshot restore / outcome:

Incident review and authorization before any reattempt:

Leave incomplete gates pending. PR approval, merge and a filled template alone do not authorize execution.
