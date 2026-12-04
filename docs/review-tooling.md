# District ITS code review tooling

Status: proposed review improvements; policy adoption, project controls and enforcement remain subject to review.

The central repository supports code review and governance across Jamf, Windows, Python and API projects. Executable projects retain their own repositories, code, evidence and production authorization.

## Review improvements

| Capability | District ITS practice | Included in this candidate |
| --- | --- | --- |
| Script metadata and section structure | Use language-native opening notes plus WHAT/WHY comments, changed behavior, execution context, blast radius and recovery. | Language-neutral [header](../templates/script-review-header.txt). |
| Documentation and semantic versioning | Standardize introductions, file purposes, version history, evidence and downloads. Select explicit files when updating versions. | Expanded project [README](../templates/project/README.md), [changelog](../templates/project/CHANGELOG.md) and adoption guidance. Automatic version bumping requires separate implementation. |
| Secret scanning and local quality checks | Offer secret, whitespace, YAML, merge-marker, private-key and large-file checks. Keep server checks and human reviews separate. | Optional [hook configuration](../templates/project/.pre-commit-config.yaml) and activation guidance. No hooks installed or scans claimed. |
| Sensitive-file exclusions and parameters | Provide placeholder examples and approved secret-provider references. Require least privilege and secret-safe logs. | Project [ignore template](../templates/project/.gitignore), checklist and execution record. |
| Separate project repositories and review branches | Keep one repository per independent project and related stages/languages together; use review branches and draft PRs. | Project starter and adoption guidance. |
| Version and language checks | Check explicit project entry points and version sources. Use District reusable lint/approval candidates with appropriate tools for each language. | Activation/evidence requirements; no duplicate workflow or asserted enforcement. |
| Readiness and operator documentation | Make prerequisites and run evidence visible before release. | PR checklist, execution record and seven-gate standard integrating both supplied documents. |
| Contributor and assistant instructions | Communicate project conventions; keep decisions in review records and verified changes in the changelog. Protect restricted evidence. | Optional [AGENTS.md](../templates/project/AGENTS.md). |
| Inventory versus state-changing scripts | Document inventory output contracts, safe failures and no secrets in results; distinguish reporting from mutation. | Adoption guidance. New executable generators require separate implementation/review. |

## Implementation requirements

A deployment implementation needs explicit artifact selection, reviewed scope, Gates 1–7, approved environment/access, CAB authorization and separate execution approval. Uploading a script into an MDM system is a production state change even if no endpoint policy immediately executes it. No automatic deployment on merge is enabled.

Checks must enumerate relevant files and use reviewed immutable action revisions. A clean hook or lint result does not prove policy compliance or safe runtime behavior. Generated templates still need implemented business logic, default dry run, explicit execute, maximum-change controls, tests and review before meeting the operational standard.

Use approved secret providers. Review file ownership/permissions, executable configuration risk, endpoint parameter exposure, account/session context and logging. Do not source untrusted configuration as shell code or assume a fallback credential path is approved.

These additions provide documentation and configuration starters. They do not import an executable generator, establish project compliance, or grant production approval.
