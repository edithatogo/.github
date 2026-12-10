# Source-only merge-conflict observer adoption

## Scope and source

This caller applies to `edithatogo/.github` on `main`, starting from commit
`078000775f7fa5349e315cd56e3521ca0615313f` (tree `ce5b927c031fe91922e1db08071243c669f35142`).
This is the repositories-with-other-open-PRs rollout cohort; that retained census
classification is not a fresh assertion that every current PR is conflict-free.

This observer applies only to the edithatogo/.github repository. Workflow files are not inherited community defaults: adding this caller does not install an observer in any other repository or on a computer. Shared community guidance, reusable security utilities, settings and the separate Rust supply-chain coordination in issue #11 retain their current scope.

Both the reusable workflow reference and `standards_revision` select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`.
The selected `.github/workflows/reusable-merge-conflict-reconcile.yml` has Git blob
`8f05c4e0f48445c1c45da0027a9f3541a2dd49f2` and SHA-256
`6d88a693cd681cbe03b426679deb68c1b780948c87e8467931eca636a46c90a4`.

The caller grants only `contents: read` and `pull-requests: read`, with no local
checkout or steps and no inherited secrets. The shared job checks out its fixed
central source with credential persistence disabled. It may acquire bounded
public Git objects and construct at most two isolated proposals per invocation;
its actual job timeout is 12 minutes. Repository/PR writes, merges, model
execution and automatic acceptance are not authorized.

PR events, pushes to the actual default branch, eligible workflow wake-ups,
daily checks and manual invocation request reconciliation. The self-loop guard
excludes the three central reconciliation workflow names. Serial GitHub
concurrency may coalesce pending events; it does not guarantee an independent
run for every event.

## Ownership and qualification

The complete current open-PR file lists were checked: #10 (`06d68d265407`), #7 (`8411150b9afe`).
Neither new path overlaps those PRs. No existing workflow, native source,
shared governance file, setting or test gate is changed.

The proposed caller passed actionlint 1.7.12 and Zizmor 1.31.1 with
`--offline --persona pedantic`. Exact canonical source/caller checks and 16
negative controls rejected altered source refs/inputs, write permissions,
inherited secrets, caller execution, unbounded timeouts, weakened serialization
or event guards, wrong branches, duplicate YAML keys and unsafe shared checkout
settings. The actual shared source bytes and 12-minute bound were verified.
The exact two-file additive diff and whitespace are checked before handoff.

The canonical community/bootstrap audit passed against the actual observed public repository settings: 13 controls passed and four were not applicable, with no failures or unknowns. The audit checks source and explicit settings observations; it does not establish provider activation or a repository-wide reuse licence. The existing privacy workflow and final proposed-head checks remain required.

## Integration

- [x] Prepare the reviewable caller and source qualification evidence.
- [ ] Recheck the current base, path ownership and applicable checks on the published PR.
- [ ] Integrate through the normal repository process after required checks pass.
- [ ] Observe a receiving-default-branch run before reporting deployment complete.

Rollback removes this new caller. No installation on a user computer or upstream
fork is implied. Existing application, data, release and security owners retain
their authority.

## Applicable source context

[AGENTS.md](https://github.com/edithatogo/.github/blob/078000775f7fa5349e315cd56e3521ca0615313f/AGENTS.md)

[README.md](https://github.com/edithatogo/.github/blob/078000775f7fa5349e315cd56e3521ca0615313f/README.md)

[CONTRIBUTING.md](https://github.com/edithatogo/.github/blob/078000775f7fa5349e315cd56e3521ca0615313f/CONTRIBUTING.md)

[.github/pull_request_template.md](https://github.com/edithatogo/.github/blob/078000775f7fa5349e315cd56e3521ca0615313f/.github/pull_request_template.md)
