---
version: 2
name: cross-cutting-vendored-virtual-file-system-embedded-d9b4
description: "ruff_db::vendored Virtual File System for Embedded Type Stubs: Before Implementing Changes Vendored Asset Packaging"
metadata:
  actual:
    adr_id: d9b46ea2-8b6f-4bd6-aa07-22f94e9a1587
    status: accepted
    candidate_group_id: 7bb021f0-3bbd-439f-958b-58cc73684f4e
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - build.rs
      - src/**
---

# ruff_db::vendored Virtual File System for Embedded Type Stubs: Before Implementing Changes Vendored Asset Packaging

Scope: applies to `crates/ty_vendored/build.rs`, `crates/ty_vendored/src/**`.

These rules are ALWAYS ACTIVE for:
- Packages responsible for bundling and resolving vendored standard library type stubs.
- In-memory virtual filesystem abstractions representing embedded static assets.

### Rules

- **R-D9B46EA2-001** MUST: Before implementing changes to vendored asset packaging or compression dependencies, developers MUST discover the dependency lock artifact in the project repository and verify that all referenced compression and filesystem interfaces match the exact locked dependency versions.

### Verify

- Discover and run the project test execution script targeting the vendored asset crate.
- Execute the workspace validation suite to verify virtual filesystem consistency tests pass.

**Accept when:**

- All unit tests verifying archive decompression and stub path existence pass without failure.
- Directory traversal tests demonstrate full bidirectional parity between physical vendor assets and ruff_db::vendored::VendoredFileSystem entries.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites executing unit and integration verification scripts.
- Verified by: Architectural and code review of changes to build scripts and vendoring crate interfaces.
- Violation handling: Pull requests attempting direct host filesystem reads for vendored stubs will be blocked.
- Violation handling: Build failures triggered if generated archives diverge from test assertions.
- Exception process: Exceptions require documented justification and sign-off from the core architecture team.
</enforcement>
