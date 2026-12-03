---
version: 2
name: 6d9602da-ddc9-4670-b79f-731e9d0d2467-ruff-db-library-adoption-for-incremental-database-and-file-system-abstractions-module-resolution-search-path-configuration-modules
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

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_module_resolver`

Applies to:
- `src/**`

## Context

- The workspace requires incremental query evaluation, caching, and file system virtualization across modular crates.
- Module resolution requires uniform access to vendored standard library typeshed definitions and search paths without coupling to ambient platform file systems.
- Internal module resolver components implement database traits and access file representations provided by ruff_db.

## Problem Statement

Direct coupling of module resolution components to host platform file systems or disparate state containers inhibits deterministic caching, complicates incremental evaluation, and impedes isolated unit testing of search paths and vendored assets.

## Decision

- **R-6D9602DA-001** MUST: Module resolution and search path configuration modules MUST use ruff_db abstractions, including SourceDb, Files, and VendoredFileSystem, for state representation and file system interaction.

## Policy Block

In scope:

- All crates and modules performing Python module resolution, search path evaluation, and incremental query database definitions.

Out of scope:

- Standalone command line utilities or scripts that do not participate in query-driven analysis or compilation pipelines.

## Rationale

- Adopting ruff_db unifies virtual file system access, standardizing how vendored typeshed packages and source files are retrieved across compilation passes.
- Coupling query databases via SourceDb and Db trait implementations guarantees consistent memoization and change invalidation during analysis.
- Abstracting file system operations through TestSystem and DbWithTestSystem enables reproducible in-memory testing without filesystem side effects.

## Consequences

Positive:

- Ensures consistent file system virtualization across resolution settings and incremental query execution.
- Simplifies test setup by providing mock database harnesses and Salsa event tracing capabilities.
- Enables deterministic caching and invalidation of resolved search paths across compilation passes.

Negative:

- Introduces architectural dependency on ruff_db trait interfaces across resolver settings and query databases.
- Requires mocking or wrapping system operations within dedicated database test structures for unit verification.

## Alternatives

- Direct host file system interaction via standard platform library functions (rejected)
  Rejected because: Bypasses incremental query caching, prevents deterministic testing, and complicates access to vendored typeshed assets.
  When valid: Acceptable for standalone external utilities requiring no state caching or isolation.
- Independent ad-hoc caching and file management per subsystem (rejected)
  Rejected because: Leads to redundant caching layers, inconsistent cache invalidation semantics, and increased memory footprint.
  When valid: Acceptable when decoupling completely independent processes with distinct lifecycle requirements.

## Risks

- Tight coupling of resolution data structures to the specific database and file abstractions of ruff_db.
  Mitigation: Define minimal trait boundaries such as Db and SourceDb to isolate resolution algorithms from storage mechanics.
  Owner: engineering team
- Misconfiguration of search paths or vendored file system roots during database initialization.
  Mitigation: Enforce structured settings constructors that validate search path invariants upon database creation.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Implement database state wrappers using appropriate storage structures and cloneable references for thread-safe access.
- Initialize search paths via centralized settings constructors that bind vendored file system handles to resolution instances.

## Continuation Context

Verify commands:

- Discover and run the project's test suite to ensure all database implementations and search path configurations compile and pass.
- Discover and run the repository linter and static analysis checks to verify compliance with architectural interface boundaries.

Accept when:

- All test suites executing against mock database structures pass with zero test failures.
- Static analysis and compilation checks verify that search path resolutions invoke virtualized database file system interfaces.

## Enforcement

- Verified by: Automated continuous integration pipeline executing repository test and linting suites.
- Verified by: Peer code reviews verifying architectural compliance and use of ruff_db interfaces.
- Violation handling: Continuous integration job failure for non-compliant direct file system accesses.
- Violation handling: Code review rejection requiring refactoring to use ruff_db contracts.
- Exception process: Submit an architecture RFC describing why virtualized database abstractions cannot satisfy functional or performance requirements.
- Exception process: Require written approval from the repository architecture review team.
