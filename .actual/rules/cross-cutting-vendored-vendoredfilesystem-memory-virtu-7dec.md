---
version: 2
name: cross-cutting-vendored-vendoredfilesystem-memory-virtu-7dec
description: "Adoption of ruff_db::vendored::VendoredFileSystem for In-Memory Virtual Stub Access: Global Instances Ruff Vendored Vendoredfilesystem Initialized"
metadata:
  actual:
    adr_id: 7decb553-3112-4dcd-8bdf-4b4a45457b4b
    status: accepted
    candidate_group_id: 775a45ec-8f8a-4440-b5bb-649348bd4c6f
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - src/**
---

# Adoption of ruff_db::vendored::VendoredFileSystem for In-Memory Virtual Stub Access: Global Instances Ruff Vendored Vendoredfilesystem Initialized

Scope: applies to `crates/ty_vendored/src/**`.

These rules are ALWAYS ACTIVE for:
- Workspace crates and modules providing or querying in-memory vendored type stubs.
- Virtual file system access routines operating on embedded archive data.

### Rules

- **R-7DECB553-001** SHOULD: Global instances of ruff_db::vendored::VendoredFileSystem SHOULD be initialized lazily using thread-safe synchronization primitives like std::sync::LazyLock to avoid repeated initialization overhead.

### Verify

- Discover the workspace build and test execution script from the repository manifest and run the unit test suite verifying virtual file system integrity.
- Discover and run the project linter and static verification harness to validate vendored path type constraints across all modules.

**Accept when:**

- The virtual file system test suite executes and confirms all vendored entries match expected metadata and path structures without errors.
- Verification checks confirm all paths queried against the virtual file system are typed as VendoredPath instances.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites verifying virtual file system consistency against embedded archives.
- Verified by: Static analysis and architectural review of module import boundaries.
- Violation handling: Pull request build failures when unit tests detecting file system stub mismatches fail.
- Violation handling: Code review rejection for direct host path lookups targeting vendored resources.
- Exception process: Submit an architectural exception request documented with memory and performance profiling rationale to the project maintainers.
</enforcement>
