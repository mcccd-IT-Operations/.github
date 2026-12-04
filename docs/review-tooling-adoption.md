# Adopting the review additions

Status: candidate templates and guidance; no organization settings, hooks, production code or execution permissions have been changed.

## Central review

Review the [operational standard](./operational-script-standard.md), [source coverage](./source-coverage.md) and [Shikomi assessment](./shikomi-feature-assessment.md) with all five pillars. Record adoption and any unresolved interpretation in the existing framework approval record. Preserve the distinction between proposed policy, implemented project controls and verified GitHub enforcement.

The configured governance repository is currently `.github`; the requested `its-review-framework` split has not been completed. Apply this package to the reviewed governance branch after re-reading live files. If governance moves, update policy links and preserve `.github` for the organization profile and eligible default community templates. Never rely on a repository rename redirect for reusable Actions workflows.

## Per-project adoption

1. Compare the existing project with these additions. Preserve code, original attribution, prior findings and local approval evidence.
2. Fill the expanded README and changelog, with actual relative file links and version/download status. Copy the language-neutral header fields into native comments; keep continuing WHAT/WHY notes accurate.
3. Add the PR checklist by link or as a completed review record. Keep the five-pillar routing table, additional owners, technical peer and final CyberSecurity review. Do not replace role approvals with a fixed approval count.
4. Create an execution record for each authorized run. Store real manifests, snapshots, logs and device/user identifiers in approved access-controlled systems. The CSV template supplies column names only; define types, validation and before/after evidence per project.
5. Assess actual support for default dry run, explicit execute, maximum changes, idempotency, timeouts, backoff and recovery. Open remediation work for gaps. Do not change historical release assets or claim compliance merely by adding documentation.
6. Record central baseline commit, local extensions and adoption PR in the project's existing adoption record. Central template changes do not edit existing PR bodies, project copies, rulesets or runtime behavior.

The state-changing parts of Adobe reset, Blueprint creation/scoping/removal, computer-group erase, Mac setup, DCU remediation and device naming need their own control assessment. Their previous review status and findings remain pending; this package does not attest that they pass the new gates.

## Local checks

The optional project hook template references Betterleaks `v1.7.3` and pre-commit-hooks `v4.5.0`, matching inspected upstream patterns. The Betterleaks hook declaration was verified at that revision; its default hook uses a Go environment. Review and approve dependencies/revisions (prefer immutable commit pins for rollout), tool availability and restricted-network behavior before installation.

After installing an approved pre-commit toolchain, from the actual project checkout:

```sh
pre-commit install
pre-commit run --all-files
```

Hooks run locally and can be bypassed. Record results and run appropriate approved secret/static checks on the server before merge. Ignore patterns do not remove already tracked secrets. A suspected credential exposure requires approved response/rotation, not merely adding a path to an ignore file. Set deliberate size exceptions for reviewed Office documents or packages instead of bypassing all large-file checks.

## CI and version checks

Use the existing District lint and pillar-approval candidates once their owners review and activate them. Avoid duplicating or weakening them through upstream generator output. Verify actual required-check names, current-head behavior, least-privilege tokens, team membership and extra routing. These templates do not activate those controls.

Add project-specific version checks only after explicitly defining entry points, version declarations, documentation and package metadata. Compare every shipped implementation against the declared release and changelog. Use read-only PR checks without production secrets; never run candidate code under a privileged `pull_request_target` context. Installing a local hook is not equivalent to a server-required check.

For Bash/sh use applicable ShellCheck and syntax checks; Zsh needs its own parser because ShellCheck does not support Zsh. Apply PowerShell/Python tooling for those languages. A Jamf inventory EA needs a documented `<result>` contract with XML-safe output, bounded reads, no mutations/secrets and failure semantics verified in sandbox; a filename alone does not prove it is read-only.

## Later enhancements requiring separate implementation

Consider explicit version consistency automation, a cross-language scaffold generator, structured manifest validation and a read-only project readiness catalog. Define contracts and meaningful tests first. Keep deployment/publishing in a separately reviewed project, bound to immutable approved artifacts and Gates 1–7. No automatic Jamf deployment is enabled by this package.
