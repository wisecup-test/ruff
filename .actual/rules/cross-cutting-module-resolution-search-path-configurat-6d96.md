---
version: 2
name: cross-cutting-module-resolution-search-path-configurat-6d96
description: "ruff_db Library Adoption for Incremental Database and File System Abstractions: Module Resolution Search Path Configuration Modules"
metadata:
  actual:
    adr_id: 6d9602da-ddc9-4670-b79f-731e9d0d2467
    status: accepted
    candidate_group_id: 13d1da23-517e-46dc-bf96-a97b9a575fde
    evidence:
      source: deep
  scope:
    root: crates/ty_module_resolver
    paths:
      - src/**
---

# ruff_db Library Adoption for Incremental Database and File System Abstractions: Module Resolution Search Path Configuration Modules

Scope: applies to `crates/ty_module_resolver/src/**`.

These rules are ALWAYS ACTIVE for:
- All crates and modules performing Python module resolution, search path evaluation, and incremental query database definitions.

### Rules

- **R-6D9602DA-001** MUST: Module resolution and search path configuration modules MUST use ruff_db abstractions, including SourceDb, Files, and VendoredFileSystem, for state representation and file system interaction.

### Verify

- Discover and run the project's test suite to ensure all database implementations and search path configurations compile and pass.
- Discover and run the repository linter and static analysis checks to verify compliance with architectural interface boundaries.

**Accept when:**

- All test suites executing against mock database structures pass with zero test failures.
- Static analysis and compilation checks verify that search path resolutions invoke virtualized database file system interfaces.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline executing repository test and linting suites.
- Verified by: Peer code reviews verifying architectural compliance and use of ruff_db interfaces.
- Violation handling: Continuous integration job failure for non-compliant direct file system accesses.
- Violation handling: Code review rejection requiring refactoring to use ruff_db contracts.
- Exception process: Submit an architecture RFC describing why virtualized database abstractions cannot satisfy functional or performance requirements.
- Exception process: Require written approval from the repository architecture review team.
</enforcement>
