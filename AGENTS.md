# AGENTS.md

## Operating model

This account's repositories are maintained by one developer. Prefer automated tests, security checks, and reproducible evidence over mandatory human approval.

Repository defaults:
- no required reviewer, CODEOWNERS approval, team assignment, or second-person gate;
- use focused pull requests and require stable automated checks;
- keep workflows read-only by default and grant writes per job;
- pin actions to immutable commits and update dependencies with Renovate;
- use Codecov OIDC only where executable tests produce real coverage;
- never commit credentials or sensitive data.

## Work-package delivery

Use a coherent, independently receivable work package as the delivery unit.
Inspect current main, related PRs and path ownership before starting a branch.
Extend an existing compatible candidate, keeping logical commits and review
repairs together. A task, milestone, experiment or receipt does not need its own
PR. Separate work where acceptance, access, ownership, rollback or a required
producer/consumer receiving boundary differs.

Assign one integrator and one writer per overlapping path. Contributors return
bounded changes and actual results; reviewers are read-only. Keep the existing
Conductor as the planning authority, one mutable readiness record and generated
summaries. Load stable rules plus the selected package's context; preserve dated
decisions separately. Do not overwrite local instructions or another candidate.

Use the [central work-package standard](https://github.com/edithatogo/repository-standards/blob/main/docs/work-package-standard.md)
when adopting the versioned manifest and deterministic resolver. Adoption is
repository-owned; this default does not add a mandatory tool, workflow, approval
or blanket readiness gate. Measure PR/CI effort per accepted capability and
context actually loaded. Source checks and smaller packets alone do not prove
maintenance savings, deployment or scientific acceptance.

## Validation

Read the receiving repository's README, contribution guidance and Conductor
workflow to identify its actual setup, validation commands and qualified
runtime. Run the checks appropriate to the change and report exact commands,
results, skips and unavailable capabilities. Do not invent a universal test
command or treat a configured workflow as evidence that it executed.

When changing shared community/bootstrap material, also use
`scripts/audit_community_bootstrap.py` in
[`repository-standards`](https://github.com/edithatogo/repository-standards).
Its README documents setup and the audit command. Pass the relevant checkout
and actual observed settings; distinguish local files from inherited defaults.
The source audit supplements the project's required hosted checks.

## Boundaries

Preserve repository-specific instructions and unrelated work. Keep examples
synthetic and generated material reproducible. Do not activate providers,
publish data or releases, or change credentials merely because a source check
passes. Use the affected repository's security policy for private reporting.

Project-specific AGENTS.md files override these defaults only where they explicitly say so.
