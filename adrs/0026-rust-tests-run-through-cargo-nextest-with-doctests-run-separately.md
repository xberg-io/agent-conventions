---
status: accepted
date: 2026-12-23
decision-makers: ["Na'aman Hirschfeld"]
---

# Rust tests run through cargo-nextest, with doctests run separately

## Context and Problem Statement

Each repository runs `cargo test` with its own tasks, scripts and CI steps, and several add their own guards against
a run that tested nothing or aborted without a verdict. xberg-enterprise already runs its integration tests through
cargo-nextest, with its own pin and installer.

## Considered Options

* cargo-nextest through a shared `rust-test` task set, with `cargo test --doc` beside it
* `cargo test` as each repository writes it

## Decision Outcome

Chosen option: "cargo-nextest through a shared `rust-test` task set, with `cargo test --doc` beside it", because
nextest names each test that aborts or hangs, fails when a selection matches no test, and reports retries as flaky,
and one task body carries those settings to every repository.

The version is the one the toolchain baseline pins (ADR-0004); the task set and the shared nextest configuration live
in xberg-io/toolchains (ADR-0005). Retries are off by default. A retry is a per-test override that names its issue.
A test is killed after 10 minutes unless a per-test override gives it longer.

xberg-enterprise keeps its own sharded integration runner and does not select the task set for it. It takes the
nextest version the baseline pins.

### Debug information

Target directories have filled developer and runner disks, so every Rust workspace root sets:

```toml
[profile.dev]
debug = "line-tables-only"

[profile.dev.package."*"]
debug = false
```

The `test` profile inherits both. `bench`, `release` and profiles that inherit `release` are unaffected, and coverage
does not use debug information. On a sample crate with common dependencies the target directory fell from 555 MB to
355 MB. Backtraces keep file and line for workspace crates; a debugger shows no local variables, and dependencies,
including the C code their build scripts compile, have no debug information. To debug with more, set
`CARGO_PROFILE_DEV_DEBUG=full` for the workspace crates, or edit the table locally for a dependency.

### Consequences

* Good, because a crash, a hang or an empty selection fails with the test or selection named.
* Good, because tests in different binaries run concurrently.
* Bad, because every test runs in its own process: `serial_test` locks, `RUST_TEST_THREADS` and in-process fixtures
  stop coordinating, so tests that share anything outside the process need a nextest test group.
* Bad, because a fixture built once per binary, such as a loaded model, is built once per test.
* Bad, because nextest runs no doctests, so there is a second command.
* Good, because smaller target directories build and cache faster and fill less disk.
* Bad, because step debugging needs the profile changed first.

### Confirmation

`toolchains.py check` fails when a repository that selects `rust-test` drifts from the generated files or redefines
`rust:test` without a reasoned override. The `rust` rule in `modules/languages/rules/rust.md` states the
policy. No check yet finds a Rust repository that has not selected the set or lacks the profile tables.

## More Information

* [nextest configuration](https://nexte.st/docs/configuration/)
