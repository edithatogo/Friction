# Source-only merge-conflict observer adoption

## Scope and source

This caller applies to `edithatogo/Friction` on `master`, starting from commit
`ef77de765b4fd600f2d5ce9931c4d2fa52729740` (tree `50a79c98c0a7b9723a7557dfd1a6d9204a4e15c4`).
This is the repositories-with-other-open-PRs rollout cohort; that retained census
classification is not a fresh assertion that every current PR is conflict-free.

This fork-specific infrastructure addition leaves the legal-access research description and any existing evidence or publication rights unchanged. It does not collect judgments, create legal conclusions, revise source attribution or publish research findings.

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

The complete current open-PR file lists were checked: #5 (`d639b74eba44`).
Neither new path overlaps those PRs. No existing workflow, native source,
shared governance file, setting or test gate is changed.

The proposed caller passed actionlint 1.7.12 and Zizmor 1.31.1 with
`--offline --persona pedantic`. Exact canonical source/caller checks and 16
negative controls rejected altered source refs/inputs, write permissions,
inherited secrets, caller execution, unbounded timeouts, weakened serialization
or event guards, wrong branches, duplicate YAML keys and unsafe shared checkout
settings. The actual shared source bytes and 12-minute bound were verified.
The exact two-file additive diff and whitespace are checked before handoff.

The contribution guide identifies a research description without a software package or defined test runner. No application, court-data or legal-evidence qualification is claimed. The exact new YAML and source-linked adoption record are checked; the unchanged privacy workflow and final proposed-head checks remain required, followed by receiving-master observer evidence.

## Integration

- [x] Prepare the reviewable caller and source qualification evidence.
- [ ] Recheck the current base, path ownership and applicable checks on the published PR.
- [ ] Integrate through the normal repository process after required checks pass.
- [ ] Observe a receiving-default-branch run before reporting deployment complete.

Rollback removes this new caller. No installation on a user computer or upstream
fork is implied. Existing application, data, release and security owners retain
their authority.

## Applicable source context

[README.md](https://github.com/edithatogo/Friction/blob/ef77de765b4fd600f2d5ce9931c4d2fa52729740/README.md)

[CONTRIBUTING.md](https://github.com/edithatogo/Friction/blob/ef77de765b4fd600f2d5ce9931c4d2fa52729740/CONTRIBUTING.md)

[.github/pull_request_template.md](https://github.com/edithatogo/Friction/blob/ef77de765b4fd600f2d5ce9931c4d2fa52729740/.github/pull_request_template.md)

[.github/workflows/privacy-secrets.yml](https://github.com/edithatogo/Friction/blob/ef77de765b4fd600f2d5ce9931c4d2fa52729740/.github/workflows/privacy-secrets.yml)
