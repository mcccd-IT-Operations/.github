# Instructions for coding assistants and contributors

This project is reviewed under District ITS governance. Read the project README, local approval/adoption records and linked central policy before making changes.

- Preserve original attribution and release history. Explain what changed and why in opening notes, section comments and changelog.
- Keep each independent tool in its own repository; keep dependent scripts and alternative implementations with that tool.
- Never commit credentials, real operator configuration, restricted manifests or unredacted logs. Use approved secret references and placeholders.
- Do not run state-changing operations against production as a validation shortcut. Use reviewed report-only defaults, explicit execute controls and conservative change limits.
- Test meaningful failure, boundary, repeat-run and recovery behavior; record actual results and untested limitations.
- Code changes require peer, impacted-pillar/additional-owner and distinct final CyberSecurity review of the final candidate. Do not invent approvals, reviewers, change tickets or policy adoption.
- Merge is separate from production execution authorization. Follow the seven gates and approved CAB / TeamDynamix change record.

These instructions communicate project expectations. They do not configure GitHub permissions or replace reviews. Add project-specific commands and limitations after verifying them; do not paste secrets into assistant session notes.
