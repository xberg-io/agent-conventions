---
status: proposed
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

### Consequences

* Good, because a crash, a hang or an empty selection fails with the test or selection named.
* Good, because tests in different binaries run concurrently.
* Bad, because every test runs in its own process: `serial_test` locks, `RUST_TEST_THREADS` and in-process fixtures
  stop coordinating, so tests that share anything outside the process need a nextest test group.
* Bad, because a fixture built once per binary, such as a loaded model, is built once per test.
* Bad, because nextest runs no doctests, so there is a second command.

### Confirmation

`toolchains.py check` fails when a repository that selects `rust-test` drifts from the generated files or redefines
`rust:test` without a reasoned override. The `rust` rule in `modules/languages/rules/rust.md` states the
policy. No check yet finds a Rust repository that has not selected the set.

## More Information

* [nextest configuration](https://nexte.st/docs/configuration/)
