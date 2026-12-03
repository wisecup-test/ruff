---
version: 2
name: cross-cutting-module-resolution-implementations-not-ex-b439
description: "ruff_db Library Adoption for Virtual Filesystem and Incremental Query Abstraction: Module Resolution Implementations Not Execute Direct"
metadata:
  actual:
    adr_id: b439568f-e6a4-4d61-8721-e7bb671bcbc9
    status: accepted
    candidate_group_id: 7ac1d426-1e83-4e9b-876e-cb7c1252e76d
    evidence:
      source: deep
  scope:
    root: crates/ty_module_resolver
    paths:
      - src/**
---

# ruff_db Library Adoption for Virtual Filesystem and Incremental Query Abstraction: Module Resolution Implementations Not Execute Direct

Scope: applies to `crates/ty_module_resolver/src/**`.

These rules are ALWAYS ACTIVE for:
- Module resolution, search path evaluation, and stub package discovery across compiler workspaces.
- Filesystem access, vendored stub queries, and module metadata lookup requiring incremental query memoization and dependency invalidation.

### Rules

- **R-B439568F-001** MUST_NOT: Module resolution implementations MUST_NOT execute direct operating system filesystem input/output operations; all file access and path checks MUST be mediated through ruff_db::Db virtual filesystem interfaces or ruff_db::vendored::VendoredFileSystem.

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
