---
type: Playbook
title: Release Workflow
description: "Cut a release: version task, CHANGELOG, clean-tree gate, commit, Swift bundle prepare, publish the GitHub release, check the publish trigger, install the released build. Use when cutting or publishing a version."
x-ai-rulez:
  kind: skill
  id: release-workflow
  metadata:
    name: release-workflow
---

# Release Workflow (shared)

Canonical publish sequence for a repo that tags versioned releases. One manifest
(`Cargo.toml` in a Rust repo) is the single source of truth for the version, and
the repo's version task syncs it to every other manifest. Task names differ per
repo: find it with `mise tasks | grep -i version`.

## 1. Set the version

Run the repo's version task. Some take the version as a `--` positional argument
(`mise run <version-task> -- X.Y.Z`), others bump one part (`major`, `minor`,
`patch`); read its description in `mise tasks`. The task rewrites the
source manifest, syncs the version to every other manifest and pinned version
constant, and refreshes lock files. Never hand-edit a manifest's `version` — use
the task so everything stays in lockstep. Verify with
`grep -m1 '^version' Cargo.toml` (or the repo's source manifest).

## 2. Update the CHANGELOG

`CHANGELOG.md` follows Keep a Changelog. Entries land under `## [Unreleased]`
between releases, never under an already-released section. At release, move
every `[Unreleased]` bullet into a new `## [X.Y.Z] - YYYY-MM-DD` section (grouped
Added / Changed / Deprecated / Removed / Fixed / Security), highlight breaking
changes, and re-create an empty `[Unreleased]`. Never tag an empty section.

Classify each entry by its effect on users. A breaking change, a changed public
output or a changed configuration format goes under the breaking or upgrade
heading, never under Fixed. A change to tests or CI only gets no entry.

## 3. Clean-tree precondition (hard gate)

Never release a dirty or failing tree.

```bash
poly lint .            # lint clean
poly fmt .             # formatting clean (a dry run; --fix writes)
```

The repo's test task must pass too (find it with `mise tasks | grep -i test`). Apply
formatting with `poly fmt --fix .` and re-stage. Fix any lint or test failure at its
source — do not release past a failure.

Run each documented command, recipe or configuration that the release adds or
changes end to end on the built artifact, including the default path without
credentials. A documented step that fails on the artifact blocks the release.

Release for exactly the platforms and server versions the project supports. Set
the floor to the oldest version that its vendor still supports, check the version
before code uses newer syntax, and publish an artifact for every target.

If the repo carries a coding-agent plugin with its own version pin
(`plugin/.ai-rulez/config.plugins.toml` `[plugin].version`, checked by its
version-sync script), run its `--check` mode here too,
against the version set in step 1:

```bash
python3 scripts/sync_plugin_version.py --check   # or the repo's equivalent
```

Step 1's version task already
chains this sync — but a narrower, similarly-named task that syncs only some
manifests is an easy trap, and running it instead silently leaves the plugin pin
behind. This is not hypothetical: it produced a real drift (`[plugin].version` vs
`Cargo.toml`) in two sibling repos on the same release day. Whatever CI runs post-tag as
`--expect <version>` to gate `publish.yaml`, run here as `--check` before you tag —
a gate that can only fire after the tag is cut turns every drift into a full
re-run of the publish flow.

## 4. Commit and push the version bump

Push the default branch before creating the tag, not after — tagging first and
pushing second risks the tag pointing at a commit the default branch never
contains if the push is rejected or rebased in between. The default branch is not
always `main`:

```bash
default=$(git symbolic-ref --short refs/remotes/origin/HEAD | sed 's|^origin/||')
git add CHANGELOG.md <each manifest and lock file the version task changed>
git commit -m "chore(release): X.Y.Z"
git push origin "HEAD:$default"
```

Stage the paths the version task reported (`git status --porcelain` lists them),
never `git add -A`: another agent's work in the tree would ship in the release commit.

## 5. Tag through the Swift prepare workflow (repos that ship the Swift binding)

A repo whose `gh workflow list` names a Prepare Swift release workflow must not be
tagged by hand. SwiftPM resolves `from:`/`exact:` to the core `vX.Y.Z` tag, so that tag's
`Package.swift` has to pin the checksum of the artifact bundle the release
actually serves. The version bump only rewrites the bundle URL and leaves the
previous checksum in place, so the bump commit is never the tag target.

Dispatch Prepare Swift release on the default branch instead:

```bash
gh workflow run prepare-swift-release.yaml --ref "$default"
```

It builds the bundle once on macOS, runs `alef sync-versions --regen` to pin its
checksum, verifies the pin, and pushes the pin commit and an annotated tag in one
non-forced `git push --atomic`. The tag then points at
`chore(release): pin the Swift artifact bundle checksum for X.Y.Z`, and the run
attaches the exact ZIP and receipt to a draft release. Publishing creates
`release/swift/<version>` at the tagged commit later. A `dry-run` dispatch stops
after the build and prints the ref plan.

The action never moves, deletes or force-pushes a ref, and its `resolve` step
fails when the tag exists. A tag created by hand therefore cannot be repaired by
rerunning the workflow: delete the tag and the empty draft release, then dispatch
it again. Without the attached seed, the publish workflow stops in `Prepare` at
`no assets to download`, every publish job is skipped and release finalize
moves the release back to draft — a release that shipped nothing. Recover a failed prepare
run with **Re-run failed jobs**: it reuses the built bytes, while a fresh run
fails once the tag exists.

## 6. Publish the GitHub release

**Do not assume what triggers your repo's publish workflow — check it.** Repos
are not uniform: some publish on the GitHub release (`on: release:
types: [published]`), some require an explicit `workflow_dispatch` with no
automatic trigger at all, and at least one fires on a tag push
(`on: push: tags:`). Read your own `.github/workflows/publish*.yaml` `on:`
block before relying on any one of these — assuming the wrong mechanism is how
a tagged, pushed release silently never reaches its registry.

In a repo without the Swift prepare workflow, create and push the tag now:

```bash
git tag -a vX.Y.Z -m "vX.Y.Z"
git push origin vX.Y.Z
gh release create vX.Y.Z --title "vX.Y.Z" --generate-notes
```

Add `--prerelease` for RC/beta tags. Prefer `--notes-file` built from the new
CHANGELOG section when the entry is rich. A bare `git tag` is not a release —
always run `gh release create`.

In a repo with it, the prepare run has already pushed the tag and opened the
draft; publish that draft (`gh release edit vX.Y.Z --draft=false`, or the GitHub
UI) so the release event starts the publish workflow.

## 7. Install the released build locally

For a repo that ships a Rust CLI:

```bash
cargo install --path .            # CLI crate at a subpath: cargo install --path crates/<cli-crate>
```

Installs the released binary from the workspace so it shadows any crates.io copy
on `$PATH`. Confirm `which <binary>` and `<binary> --version` reflect X.Y.Z.

## 8. Clean up build artifacts

```bash
mise run clean    # runs cargo clean (removes target/) plus repo-specific cleanup
```

Reclaims disk by removing build output and generated caches (`target/`, `dist/`).
Where no `clean` task exists, run the toolchain's own clean (`cargo clean`).

## Anti-patterns

- Hand-editing a manifest's `version` instead of the version task.
- `git add -A` in the release commit.
- Releasing a dirty or lint/test-failing tree.
- Tagging without `gh release create`.
- Tagging a Swift artifact-bundle repo by hand instead of dispatching Prepare Swift release.
- AI attribution in commit/tag/release text.
