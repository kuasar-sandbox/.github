# Contributing to Kuasar Sandbox

Thank you for helping improve Kuasar Sandbox. This guide provides the organization-wide defaults; a repository may add more specific build or review requirements.

## Choose the owning repository

| Change | Repository |
| --- | --- |
| Project overview, aggregate release, cross-component E2E, demo, or shared CI | `kuasar-sandbox/kuasar-sandbox` |
| E2B API, node lifecycle, proxy, resource admission, or cluster control plane | `kuasar-sandbox/orchestrator` |
| MicroVM lifecycle, snapshot/restore, guest control, VMM integration, or vhost block path | `kuasar-sandbox/sandboxer` |
| Image/snapshot data access, storage, manifest, cache, or encryption | `kuasar-sandbox/accelerator` |
| eBPF vSwitch, network allocation, isolation, tunnel, or external policy-gateway integration | `kuasar-sandbox/connector` |
| Guest kernel, runtime bundle, init environment, or flatten-ctl image-building tools | `kuasar-sandbox/guest-runtime` |

## Issues and proposals

**Open a proposal issue for discussion first** if you plan to do any of the following.

- Add a feature, even if it is optional or disabled by default.
- Change a public API, CLI, configuration option, default behavior or compatibility guarantee.
- Change the architecture, component responsibilities, cross-component behavior or protocols.
- Change a persisted format, data lifecycle, trust boundary, deployment requirement or upgrade path.

**You can submit a PR directly** for documentation, tests, a focused fix that restores agreed behavior, or a behavior-preserving internal refactor. If a fix also changes a contract listed above, propose that change first.

Search existing issues and reuse a matching proposal. Discuss a single-component change in its owning repository. For cross-component work, open one RFC in the [project repository](https://github.com/kuasar-sandbox/kuasar-sandbox/issues). Submit each implementation PR in the repository that owns the code.

Explain the use case and why existing behavior falls short. Outline the smallest viable change, its scope and alternatives, and the responsibilities of each affected component. Cover compatibility, security, deployment impact and how to verify the result.

**Wait for a maintainer to explicitly accept the design and scope in the issue before starting implementation or opening an implementation PR, including a draft.** Link the proposal and the acceptance decision in every implementation PR. Passing CI does not count as proposal acceptance.

Target `main` for new features. Use supported release branches for maintenance fixes.

Do not put credentials, customer data, private infrastructure details, or unredacted production logs in an issue. Report vulnerabilities through the project repository's private security channel.

## Workspace

The standard source workspace places the project repository and five component repositories next to one another:

```text
workspace/
├── kuasar-sandbox/
├── orchestrator/
├── sandboxer/
├── accelerator/
├── connector/
└── guest-runtime/
```

Clone only the repository needed for a component-local change. Clone all six when running project-level builds or exact-source integration tests. Each repository README documents its supported local commands and prerequisites.

## Public Fork workflow

Use GitHub's **Fork** action for the repository that owns the change, clone your public Fork, and keep the upstream repository as a separate remote:

```sh
git clone https://github.com/<you>/<repository>.git
cd <repository>
git remote add upstream https://github.com/kuasar-sandbox/<repository>.git
git fetch upstream
git switch -c <topic> upstream/main
```

Commit and push the topic branch to your Fork, then open a pull request against the owning upstream branch through GitHub. Do not put credentials in a remote URL.

CI starts automatically on ready PRs from any public fork or the upstream repository. You need neither organization membership nor maintainer approval to start CI. Push updates to the same branch to run CI again on the original PR. Drafts wait until you mark them ready for review.

To update an unchanged Fork default branch, use a fast-forward:

```sh
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main
```

If the fast-forward refuses because your Fork `main` contains work, preserve that work and reconcile it on a topic branch. Do not make `reset --hard` or a force-push of Fork `main` the default synchronization procedure. Rebase or merge a topic branch when appropriate for the repository, and use `--force-with-lease` only for a topic branch whose history you intentionally own.

## Pull requests

- Base work on the latest appropriate target branch (`main`, or a supported `release/vMAJOR.MINOR.x` maintenance line) and keep the pull request focused.
- Link the accepted proposal and decision when required. For other changes, link any relevant issue.
- Separate unrelated cleanup and functional changes.
- Explain the rationale, user-visible behavior, validation performed, and intentionally excluded scope.
- Preserve existing copyright, attribution, NOTICE, SPDX, and third-party license declarations.
- Do not commit generated reports, caches, credentials, private data, or local build artifacts unless the repository explicitly requires them.

For a cross-repository change, open reviewable companion pull requests and link them in both directions. Companion PRs may also come from public forks. CI verifies each companion's current base, head and integration commit. Record the exact companion repository, pull-request number, branch, and commit used for integration validation. Do not assume that merging one repository silently updates another.

## Validation

Run the repository's documented unit, race, static-analysis, and build checks that apply to the change. Tests requiring KVM, root, eBPF, systemd, external storage, or the complete source workspace must state those prerequisites and must not report a skipped suite as a completed validation.

Kuasar Sandbox uses privileged Integration E2E for selected changes. All PRs must pass the required checks on the current integration commit before merge. Before execution, CI operators must verify that candidate code cannot access release credentials, source-materialization tokens, persistent Runner credentials or another task's writable state. Separate runner labels or root filesystems alone do not establish that boundary. If the execution environment cannot meet these requirements, block privileged execution until the environment is repaired. A skipped required test blocks acceptance. See the [central CI contract](https://github.com/kuasar-sandbox/kuasar-sandbox/blob/main/docs/ci.md) for exact admission, companion declarations and integration-commit validation.

## Documentation changes

Follow the [documentation policy](https://github.com/kuasar-sandbox/kuasar-sandbox/blob/main/CONTRIBUTING.md#documentation-contributions). Publish complete English at `name.md`; preserve existing Chinese as `name_zh.md` with reciprocal language selectors. Existing complete English-only documents may remain English-only. Keep requirements, API/configuration identifiers, examples, diagrams, facts and links synchronized across a maintained pair. Record source revisions and evidence for factual corrections. A summary or a passing language detector does not establish a complete translation.

## Licensing of contributions

By submitting a contribution, you agree that it is licensed under the license that applies to the files being changed. New project files without a different explicit license declaration are contributed under the Apache License 2.0.

Only submit material that you have the right to contribute. Third-party or differently licensed files, patches, generated sources, kernel material, and bundled binaries must retain their applicable notices and source obligations.

## Community conduct

Participation is governed by the organization [Code of Conduct](https://github.com/kuasar-sandbox/.github/blob/main/CODE_OF_CONDUCT.md).
