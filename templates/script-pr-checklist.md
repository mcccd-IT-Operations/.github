# Script pull request checklist

Status: pending evidence and review. Copy into a PR or link a completed project record. Source: supplied *Script Pull Request & Execution Checklist.docx*. Execution-time items are separated into the [execution record](./script-execution-record.md); they cannot truthfully be completed before running the approved artifact.

## Change summary

| Field | Details |
| --- | --- |
| Change ticket / issue | Pending |
| Project / repository / PR | Pending |
| Author / change owner | Pending |
| Target environments | Sandbox / staging / production — specify |
| Purpose and expected blast radius | Target identities/types, estimated count, affected support structures, products and users |
| Final candidate commit / version | Pending |
| Routing / approval record | Pending; assess all five pillars and additional affected owners |

## Gates 1 and 2: code quality and testing

- [ ] Script is version controlled; no hardcoded credentials, tokens or secrets.
- [ ] Static analysis and secret scanning passed; attach tool versions, scope, results and candidate commit.
- [ ] Safe repeat execution reaches the same end state; include already-completed and interrupted operations.
- [ ] Fail-fast/error handling, API timeouts and rate-limit backoffs are implemented and tested.
- [ ] `--max-changes` or an explicitly reviewed language-equivalent parameter exists with a conservative default; record threshold and boundary tests.
- [ ] Core logic, empty inputs, nulls, malformed inputs, partial failures and rollback paths have automated results or documented manual results where automation is impractical.
- [ ] Script defaults to report-only; live changes require an explicit execute flag. Tests prove dry run sends no writes, webhooks or emails.
- [ ] Opening notes and WHAT/WHY section comments match actual behavior, defaults, privileges, limitations and recovery.
- [ ] Script, documentation, changelog and package versions are consistent; historical release assets remain unchanged.

## Gate 3: sandbox validation

- [ ] End-to-end sandbox run completed with realistic volume and production-equivalent permissions.
- [ ] Exact IAM role/service-account permissions were tested and least privilege verified; record role references, never secret values.
- [ ] Runtime, memory and API rate consumption are acceptable and supported by evidence.

## Review decisions and handoff

- [ ] Infrastructure, Development, Business ERPs, End Point Engineering and CyberSecurity impact assessments have named representatives and dispositions.
- [ ] Every additional required product/support/data/identity owner has a recorded disposition and approval where required.
- [ ] Technical peer other than author and every required pillar/owner approved the final candidate; acknowledged Not applicable decisions include reasons.
- [ ] Final CyberSecurity approval is after required reviews and distinct from author and approving peer.
- [ ] Findings, unresolved requests for changes, routing and check results are resolved by a maintainer before merge.
- [ ] The separate execution record is prepared for Gates 4–7, including manifest validation, backup and CAB / TeamDynamix authorization.

Record each evidence link, result, reviewer and commit. Leave unfinished items pending. Documentation-only changes explain execution-gate applicability; they do not claim a production run occurred. This checklist does not configure branch protection or prove that existing projects comply.
