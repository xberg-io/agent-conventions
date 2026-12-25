# Org architecture decision records

The org-wide decision log is [`adrs/`](../adrs/), in MADR 4 as adrlint generates it; ADR 0000 records the
convention. Repository logs cite these records as `org ADR-NNNN` instead of restating them. This index lives outside
`adrs/` because adrlint lints every Markdown file in the log; add a row in the same change as a new record.

| ADR                                                                                       | Title                                                              | Status   | Date       |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------ | -------- | ---------- |
| [0000](../adrs/0000-record-architecture-decisions.md)                                     | Record architecture decisions                                      | accepted | 2026-10-30 |
| [0001](../adrs/0001-polyrepo-with-a-root-workspace.md)                                    | Polyrepo with a root workspace                                     | accepted | 2026-03-15 |
| [0002](../adrs/0002-rust-cores-with-alef-generated-bindings.md)                           | Rust cores with alef-generated bindings                            | accepted | 2026-04-23 |
| [0003](../adrs/0003-licensing-line.md)                                                    | Licensing line                                                     | accepted | 2026-06-27 |
| [0004](../adrs/0004-mise-toolchain-baseline.md)                                           | Mise toolchain baseline                                            | accepted | 2026-10-27 |
| [0005](../adrs/0005-mise-tasks-and-shared-task-sets.md)                                   | Mise tasks and shared task sets                                    | accepted | 2026-10-29 |
| [0006](../adrs/0006-poly-as-the-single-lint-and-format-gate.md)                           | Poly as the single lint and format gate                            | accepted | 2026-07-02 |
| [0007](../adrs/0007-ai-rulez-with-shared-agent-conventions-modules.md)                    | ai-rulez with shared agent-conventions modules                     | accepted | 2025-12-29 |
| [0008](../adrs/0008-pin-actions-to-major-tags.md)                                         | Pin actions to major tags                                          | accepted | 2026-10-27 |
| [0009](../adrs/0009-macos-runners-macos-26-only.md)                                       | macOS runners macos-26 only                                        | accepted | 2026-10-28 |
| [0010](../adrs/0010-starlight-docs-sites-with-the-shared-theme.md)                        | Starlight docs sites with the shared theme                         | accepted | 2026-07-07 |
| [0011](../adrs/0011-shared-cargo-feature-flag-names.md)                                   | Shared Cargo feature flag names                                    | accepted | 2026-07-30 |
| [0012](../adrs/0012-language-tooling-policy.md)                                           | Language tooling policy                                            | accepted | 2026-10-27 |
| [0013](../adrs/0013-renovate-extends-the-toolchains-preset.md)                            | Renovate extends the toolchains preset                             | accepted | 2026-10-27 |
| [0014](../adrs/0014-shared-assets-and-distribution-channels.md)                           | Shared assets and distribution channels                            | accepted | 2026-08-07 |
| [0015](../adrs/0015-ai-rulez-runs-at-latest-through-npx.md)                               | ai-rulez runs at latest through npx                                | accepted | 2026-10-30 |
| [0016](../adrs/0016-agent-plugin-bundles-ship-local-brand-assets.md)                      | Agent plugin bundles ship local brand assets                       | accepted | 2026-10-30 |
| [0017](../adrs/0017-the-poly-hooks-run-ai-rulez-through-the-npm-channel.md)               | The poly hooks run ai-rulez through the npm channel                | accepted | 2026-10-30 |
| [0018](../adrs/0018-bound-paid-evaluations-through-reserved-egress.md)                    | Bound paid evaluations through reserved egress                     | proposed | 2026-10-30 |
| [0019](../adrs/0019-gh-actions-updater-owns-action-pin-updates.md)                        | gh-actions-updater owns action pin updates                         | accepted | 2026-10-31 |
| [0020](../adrs/0020-bind-ai-runtime-preflights-to-original-consumer-worktrees.md)         | Bind AI runtime preflights to original consumer worktrees          | proposed | 2026-10-31 |
| [0022](../adrs/0022-gate-the-start-context-with-native-ai-rulez-exposure.md)              | Gate the start context with native ai-rulez exposure               | proposed | 2026-11-06 |
| [0023](../adrs/0023-pin-third-party-github-actions-to-commit-shas.md)                     | Pin third-party GitHub Actions to commit SHAs                      | proposed | 2026-11-16 |
| [0024](../adrs/0024-publish-the-commercial-docs-from-the-public-xberg-pro-repository.md)  | Publish the commercial docs from the public xberg-pro repository   | accepted | 2026-11-18 |
| [0025](../adrs/0025-drop-intel-macos-x86-64-apple-darwin-support-org-wide.md)             | Drop Intel macOS (x86_64-apple-darwin) support org-wide            | accepted | 2026-12-04 |
| [0026](../adrs/0026-rust-tests-run-through-cargo-nextest-with-doctests-run-separately.md) | Rust tests run through cargo-nextest, with doctests run separately | accepted | 2026-12-23 |
