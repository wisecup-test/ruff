---
version: 2
name: cross-cutting-vendored-virtual-file-system-embedded-1604
description: "ruff_db::vendored Virtual File System for Embedded Type Stubs: Shared Instance Ruff Vendored Vendoredfilesystem Exposed"
metadata:
  actual:
    adr_id: 160496f9-2623-42a6-9b28-733280a43bb4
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

# ruff_db::vendored Virtual File System for Embedded Type Stubs: Shared Instance Ruff Vendored Vendoredfilesystem Exposed

Scope: applies to `crates/ty_vendored/build.rs`, `crates/ty_vendored/src/**`.

These rules are ALWAYS ACTIVE for:
- Packages responsible for bundling and resolving vendored standard library type stubs.
- In-memory virtual filesystem abstractions representing embedded static assets.

### Rules

- **R-160496F9-001** MUST: The shared instance of ruff_db::vendored::VendoredFileSystem MUST be exposed through a synchronized lazy initialization construct to prevent duplicate archive decompression and redundant allocations across execution threads.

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
