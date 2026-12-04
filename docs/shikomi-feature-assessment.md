# Shikomi patterns for District ITS code review

Assessment date: 2026-12-03. Reference: [Shikomi at commit 6c7c9f8](https://github.com/maparker/shikomi/tree/6c7c9f82e07cf4d293fdfc450c14b0d70bc78e16), by Matthew Parker. Inspected README, template/workflow generators, pre-commit configuration, readiness checklist and license. This is a focused assessment of reusable patterns, not a complete security audit or certification of Shikomi.

The District repository's purpose is code review and governance. Shikomi generates macOS management scripts; its scaffolding ideas can improve review consistency across Jamf, Windows, Python and API projects without making the governance repository a deployment system.

## Patterns and additions

| Shikomi pattern and source | District ITS adaptation | Included in this candidate |
| --- | --- | --- |
| Script metadata and section structure in [template generator](https://github.com/maparker/shikomi/blob/6c7c9f82e07cf4d293fdfc450c14b0d70bc78e16/lib/templates.sh) | Use language-native opening notes plus WHAT/WHY/changed behavior, execution context, blast radius and recovery. | Language-neutral [header](../templates/script-review-header.txt). |
| Automatic README and changelog; semantic versioning in [README](https://github.com/maparker/shikomi/blob/6c7c9f82e07cf4d293fdfc450c14b0d70bc78e16/README.md) | Standardize project introduction, file purpose, version history, evidence and downloads. Select explicit files rather than a generator's most-recently-modified script guess. | Expanded project [README](../templates/project/README.md), [changelog](../templates/project/CHANGELOG.md) and adoption guidance. Automatic version bumping remains a future project-specific implementation. |
| Secret scanning and local quality hooks in [pre-commit configuration](https://github.com/maparker/shikomi/blob/6c7c9f82e07cf4d293fdfc450c14b0d70bc78e16/.pre-commit-config.yaml) | Offer local secret, whitespace, YAML, merge-marker, private-key and large-file checks. Keep mandatory server checks and human reviews separate. | Optional [hook configuration](../templates/project/.pre-commit-config.yaml) and activation guidance. No hooks installed or scans claimed. |
| Sensitive-file exclusions and secret-aware parameters | Provide placeholder examples and approved secret-provider references. Require least privilege and secret-safe logs; no assumed adoption of a particular password manager. | Project [ignore template](../templates/project/.gitignore), checklist and execution record. |
| Micro-repository mode and feature branches | One repository per independent project; related stages/languages stay together. Use review branches and draft PRs. | Project starter and adoption guidance; no project relocation. |
| Version validation and ShellCheck workflow generation in [workflow generator](https://github.com/maparker/shikomi/blob/6c7c9f82e07cf4d293fdfc450c14b0d70bc78e16/lib/workflows.sh) | Check explicit project entry points and version sources. Use existing District reusable lint/approval candidates; Bash/sh ShellCheck, Zsh-native checks, PowerShell analysis and Python lint as applicable. | Activation/evidence requirements documented; no duplicate workflow or asserted enforcement. |
| Readiness checklist and operator documentation | Make review prerequisites and run evidence visible before release. | PR checklist, execution record and seven-gate standard integrating both supplied documents. |
| Assistant conventions and session diary | Supply neutral contributor/assistant expectations. Keep decisions in review records and verified changes in the changelog, with restricted evidence protected. | Optional [AGENTS.md](../templates/project/AGENTS.md); no automatic session diary or approval claims. |
| Distinct regular scripts and Jamf Extension Attributes | Distinguish state-changing automation from inventory-only reports; document EA result contract, no secrets in results and safe failure behavior. | Adoption guidance. New executable EA/scaffold generators are deferred to a separately reviewed project. |

## Patterns requiring changes before use

Shikomi's workflow generator publishes scripts to Jamf on pushes to main/master. Do not copy that workflow into the central review repository. A District deployment implementation needs explicit artifact selection, reviewed scope, Gates 1–7, approved environment/access, CAB authorization and separate execution approval. Uploading a script into an MDM system is itself a production state change even if no endpoint policy immediately executes it.

The inspected validation generator selects a first matching shell file and contains a ShellCheck action referenced by mutable `master`. District checks should enumerate explicit relevant files and use reviewed immutable action revisions. A clean hook or lint result is not proof of policy compliance or safe runtime behavior.

The inspected regular-script template has TODO business logic and does not implement the supplied documents' default dry run, explicit execute switch or maximum-change circuit breaker. Generated scripts therefore still need implementation, tests and review before meeting this standard. The upstream README's “production-ready” description does not establish District approval.

Shikomi offers file-based secrets sourced as shell code and fallback to Jamf parameters. Do not adopt those paths automatically: review file ownership/permissions, executable configuration risk, endpoint exposure, context and logging. District-approved providers and least privilege must be established per project.

## Attribution and scope

This package contains newly written District guidance and simple configuration patterns. No Shikomi generator or deployment code is imported. Shikomi uses the MIT license; retain Matthew Parker's copyright and the full license if its code or substantial documentation is copied in a later change. Its licensing does not establish a license for District code. See [upstream LICENSE](https://github.com/maparker/shikomi/blob/6c7c9f82e07cf4d293fdfc450c14b0d70bc78e16/LICENSE).
