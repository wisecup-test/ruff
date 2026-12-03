---
version: 2
name: cross-cutting-search-path-relativizations-transformati-4f07
description: "ruff_db Library Adoption for Virtual Filesystem and Incremental Query Abstraction: Search Path Relativizations Transformations Construct Ruff"
metadata:
  actual:
    adr_id: 4f0752bc-53b4-4d03-9b5e-c2776654a218
    status: accepted
    candidate_group_id: 7ac1d426-1e83-4e9b-876e-cb7c1252e76d
    evidence:
      source: deep
  scope:
    root: crates/ty_module_resolver
    paths:
      - src/**
---

# ruff_db Library Adoption for Virtual Filesystem and Incremental Query Abstraction: Search Path Relativizations Transformations Construct Ruff

Scope: applies to `crates/ty_module_resolver/src/**`.

These rules are ALWAYS ACTIVE for:
- Module resolution, search path evaluation, and stub package discovery across compiler workspaces.
- Filesystem access, vendored stub queries, and module metadata lookup requiring incremental query memoization and dependency invalidation.

### Rules

- **R-4F0752BC-001** SHOULD: Search path relativizations and path transformations SHOULD construct ruff_db::files::FilePath abstractions to maintain query cache stability across incremental updates.

### Verify

- Discover the workspace test execution script from project metadata and run module resolution test suites to verify database query caching and virtual filesystem integration.
- Discover and run the workspace static analysis configuration to confirm no disallowed direct filesystem input/output calls exist in module resolution routines.

**Accept when:**

- All module resolution query test suites pass without triggering unexpected query re-execution events.
- Static analysis checks confirm zero violations of the disallowed filesystem input/output policy across the module resolution codebase.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites executing incremental query validation and cache invalidation assertions.
- Verified by: Static analysis linting rules detecting prohibited direct operating system filesystem calls.
- Verified by: Peer review on changes modifying module resolution signatures or database integration boundaries.
- Violation handling: Automated continuous integration gates reject pull requests containing direct filesystem calls or un-memoized resolution functions.
- Violation handling: Code containing prohibited input/output calls must be refactored to use database-mediated file abstractions before merge approval.
- Exception process: Exceptions for diagnostic or benchmark utilities must be approved by the architecture group and documented with in-code justifications.
</enforcement>
