---
type: Decision
title: Rust Conventions
paths:
  - "**/*.rs"
  - "**/Cargo.toml"
x-ai-rulez:
  kind: rule
  id: rust
  metadata:
    priority: high
---

- Rust 2024 edition; `cargo fmt` and `clippy -D warnings` are clean.
- Library errors: a derive-based error type (thiserror); applications: a context-adding one (anyhow). Propagate with `?`; no `.unwrap()` or panics in library code.
- Every `unsafe` block carries a `// SAFETY:` comment stating the invariant.
- `&str` over `String` in parameters, `Cow<'_, str>` for conditional ownership. `pub(crate)` for internal items; workspace dependency inheritance in multi-crate repos.
- Follow the Rust API Guidelines: `as_`/`to_`/`into_` conversions, `field()` getters, common traits derived eagerly, newtypes or enums instead of `bool` parameters, private struct fields.
- Unit tests in `#[cfg(test)]`, integration tests in `tests/`; benchmarks with criterion.
- Run tests with `mise run rust:test` (cargo-nextest, then `cargo test --doc`; the `rust-test` task set of `xberg-io/toolchains`). Scripts and CI that select their own tests call `cargo nextest run` and keep a `cargo test --doc` step; a repository with only binaries sets `RUST_DOCTESTS = "false"` and omits it.
- nextest runs each test in its own process: `#[serial]` and `RUST_TEST_THREADS` keep nothing apart. Tests sharing a database, port, browser or file go in a test group in `.config/nextest.toml`. No blanket retries: a retry is a per-test override naming its issue.
- The workspace root sets `[profile.dev] debug = "line-tables-only"` and `[profile.dev.package."*"] debug = false` (ADR-0026). Debug with `CARGO_PROFILE_DEV_DEBUG=full` rather than committing more.
- xberg-enterprise keeps its own sharded integration runner, at the baseline's nextest version.
- Never set `build.incremental` in `.cargo/config.toml`: it forces incremental release builds, and overrides a developer's `incremental = false` for sccache.
- `cargo deny` (`deny.toml`) gates dependencies; commit `Cargo.lock`.
- Gate each item by exactly the features its callers use. When you change a feature gate, build and lint the feature sets that gate affects, with warnings as errors.
- `tracing` is the only logging surface. `println!`, `eprintln!`, `print!`, `eprint!` and `dbg!` are denied in production code: clippy `print_stdout`, `print_stderr` and `dbg_macro` set to `deny` in `[workspace.lints.clippy]` with `[lints] workspace = true` in every member crate (`[lints.clippy]` in a single-crate repo).
- Exempt: a CLI's machine-readable result on stdout or an interactive prompt (`#[expect(clippy::print_stdout, reason = "...")]`), and `cargo:` directives in `build.rs`. Test files that print carry a file-level `#![allow(...)]`.
- Libraries emit and never install a subscriber; level semantics, span naming and the instrumentation checklist are in the `tracing-conventions` skill.
