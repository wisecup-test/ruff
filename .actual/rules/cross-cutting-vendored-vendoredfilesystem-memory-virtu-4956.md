---
version: 2
name: cross-cutting-vendored-vendoredfilesystem-memory-virtu-4956
description: "Adoption of ruff_db::vendored::VendoredFileSystem for In-Memory Virtual Stub Access: Path Lookups Against Virtual File System"
metadata:
  actual:
    adr_id: 4956509f-4ce1-45c8-bd55-426ad5ed4fb9
    status: accepted
    candidate_group_id: 775a45ec-8f8a-4440-b5bb-649348bd4c6f
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - src/**
---

# Adoption of ruff_db::vendored::VendoredFileSystem for In-Memory Virtual Stub Access: Path Lookups Against Virtual File System

Scope: applies to `crates/ty_vendored/src/**`.

These rules are ALWAYS ACTIVE for:
- Workspace crates and modules providing or querying in-memory vendored type stubs.
- Virtual file system access routines operating on embedded archive data.

### Rules

- **R-4956509F-001** MUST: Path lookups against the virtual file system MUST be validated and constructed using ruff_db::vendored::VendoredPath to guarantee UTF-8 safety and path normalization.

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
