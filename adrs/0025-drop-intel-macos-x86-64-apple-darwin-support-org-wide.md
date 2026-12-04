---
status: accepted
date: 2026-12-04
decision-makers: ["Na'aman Hirschfeld"]
amends: ["0009"]
---

# Drop Intel macOS (x86_64-apple-darwin) support org-wide

## Context and Problem Statement

Microsoft's last x86_64 macOS ONNX Runtime release is 1.23.2. The org moves to ONNX Runtime 1.24 or later (fastembed and
ort api-24), so an Intel macOS build either stays on a frozen 1.23.2 or goes without ONNX Runtime features. Keeping Intel
also meant scarce `macos-26-intel` runners. ADR 0009 pins darwin CI to `macos-26` and `macos-26-intel`; only its Intel
half is withdrawn here.

## Considered Options

* Keep Intel macOS with ONNX Runtime frozen at 1.23.2
* Keep Intel macOS built without ONNX Runtime features
* Drop Intel macOS

## Decision Outcome

Chosen option: "Drop Intel macOS", because both ways of keeping it cost more than the audience justifies: a frozen
ONNX Runtime holds every other platform back, and an Intel build without ONNX Runtime ships a different product.

Darwin CI and builds run on `macos-26` only, and macOS artifacts are `aarch64-apple-darwin`. Intel hosts fail closed with
a clear error rather than fetching a missing or mismatched artifact. Intel iOS simulator (`x86_64-apple-ios`) and Linux
and Windows x86_64 are unaffected. ADR 0009 stays in force for `macos-26`.

### Consequences

* Good, because ONNX Runtime can follow current releases on every platform.
* Good, because no job waits on a `macos-26-intel` runner.
* Bad, because Intel Mac users must build from source where a project supports it, or use Linux or a container.

### Confirmation

The `xberg-io/actions` `setup-onnx-runtime` action rejects Intel macOS hosts, covered by its bats suite
(`setup-onnx-runtime/tests/scripts.bats`). The prebuilt-binary `xberg-io/homebrew-tap` formulae (html-to-markdown,
libhtml-to-markdown, libts-pack, ts-pack and xberg) declare `depends_on arch: :arm64` under `on_macos`. The source-build
formulae (alef, crawlberg, liter-llm) are rendered by their producer repos and ship no Intel bottle. `xberg-enterprise`
provisioning scripts exit with an explicit error on Intel macOS.

## Pros and Cons of the Options

### Keep Intel macOS with ONNX Runtime frozen at 1.23.2

* Good, because Intel users keep a full-featured build.
* Bad, because the org cannot adopt ONNX Runtime 1.24 or later on any platform.

### Keep Intel macOS built without ONNX Runtime features

* Good, because Intel users keep a binary.
* Bad, because the Intel build differs from every other platform and needs its own feature matrix and tests.

### Drop Intel macOS

* Good, because one macOS architecture and one runner label remain.
* Bad, because Intel Macs lose a native build.
