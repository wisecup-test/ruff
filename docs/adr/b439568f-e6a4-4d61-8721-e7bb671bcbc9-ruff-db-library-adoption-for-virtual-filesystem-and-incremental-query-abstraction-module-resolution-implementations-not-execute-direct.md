---
version: 2
name: b439568f-e6a4-4d61-8721-e7bb671bcbc9-ruff-db-library-adoption-for-virtual-filesystem-and-incremental-query-abstraction-module-resolution-implementations-not-execute-direct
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

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_module_resolver`

Applies to:
- `src/**`

## Context

- Module resolution requires evaluating hierarchical search paths across first-party source roots, vendored standard libraries, typeshed stubs, and site packages.
- Direct operating system filesystem access causes significant input/output latency and lacks dependency tracking mechanisms for incremental compilation.
- Adopting ruff_db provides a centralized query database and virtual filesystem abstraction that tracks file identity and memoizes resolution results.
- Standardizing module resolution on database-mediated queries prevents cache invalidation cascades when files change in lower-priority search roots.

## Problem Statement

Module resolution in a high-performance language server must evaluate directory hierarchies, stub packages, and standard library versions while preserving sub-millisecond incremental update latency. Direct operating system filesystem access causes excessive input/output overhead and prevents fine-grained cache invalidation across incremental workspace edits.

## Decision

- **R-B439568F-001** MUST_NOT: Module resolution implementations MUST_NOT execute direct operating system filesystem input/output operations; all file access and path checks MUST be mediated through ruff_db::Db virtual filesystem interfaces or ruff_db::vendored::VendoredFileSystem.

## Policy Block

In scope:

- Module resolution, search path evaluation, and stub package discovery across compiler workspaces.
- Filesystem access, vendored stub queries, and module metadata lookup requiring incremental query memoization and dependency invalidation.

Out of scope:

- Standalone command-line initialization logic that configures operating system environments prior to database instantiation.
- Synthetic unit test fixtures verifying pure name parsing or string formatting algorithms without filesystem state.

Exceptions:

- **EXC-20-001** Isolated unit testing of pure string manipulation or identifier parsing where database tracking is irrelevant
  Approval: Architecture lead or module resolution maintainer
  Documentation: Documented in test harness comments stating the reason for omitting database context

## Rationale

- Routing module resolution through ruff_db::Db enables incremental query memoization, ensuring mutations in lower-priority search paths do not trigger re-computation of resolved modules.
- Representing resolved files through ruff_db::files::File and ruff_db::files::FilePath decouples resolution logic from physical operating system storage, facilitating in-memory test mocks.
- Using ruff_db::vendored::VendoredFileSystem permits bundling standard library stubs and version metadata directly in compiler memory without runtime disk dependencies.

## Consequences

Positive:

- Incremental module resolution queries are automatically memoized, preventing redundant re-computations during editing cycles.
- Filesystem access is fully virtualized, enabling hermetic, deterministic unit and regression testing without disk side effects.
- Fine-grained query dependencies prevent cache invalidation cascades when unrelated files are modified in lower-precedence search paths.

Negative:

- All resolution functions and helper methods must accept database context parameters, increasing API surface complexity.
- Engineers must strictly adhere to virtual filesystem query patterns and cannot use standard library operating system path primitives.
- Debugging resolution behavior requires analyzing query dependency graphs and event logs rather than inspecting raw disk state.

## Alternatives

- Direct Operating System Filesystem Input/Output (rejected)
  Rejected because: Direct operating system disk operations incur heavy input/output latency and lack incremental dependency tracking, forcing complete cache invalidation upon any filesystem mutation.
  When valid: Valid only in one-shot batch scripts with no incremental compilation or language server lifecycle requirements.
- Ad-hoc In-Memory Path Cache (rejected)
  Rejected because: Ad-hoc caching structures lack fine-grained query dependency tracking, creating race conditions and stale cache reads across multi-threaded compilation phases.
  When valid: Valid only in isolated single-threaded utilities with immutable search paths.

## Risks

- Direct filesystem operations bypassing the database abstraction and breaking incremental query invalidation.
  Mitigation: Enforce static analysis rules disallowing direct operating system filesystem input/output methods in resolution code.
  Owner: Core Engineering Team
- Over-invalidation of resolution caches caused by coarse search path watch events.
  Mitigation: Structure query inputs around specific module path components rather than coarse directory timestamps.
  Owner: Architecture Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Pass ruff_db::Db references as the primary context parameter to all public and internal module resolution query functions.
- Instantiate vendored standard library stubs and version constraints through ruff_db::vendored::VendoredFileSystem rather than reading from disk.
- Verify query memoization by asserting that resolution queries do not re-execute when mutating files in lower-priority search roots.

## Continuation Context

Verify commands:

- Discover the workspace test execution script from project metadata and run module resolution test suites to verify database query caching and virtual filesystem integration.
- Discover and run the workspace static analysis configuration to confirm no disallowed direct filesystem input/output calls exist in module resolution routines.

Accept when:

- All module resolution query test suites pass without triggering unexpected query re-execution events.
- Static analysis checks confirm zero violations of the disallowed filesystem input/output policy across the module resolution codebase.

## Enforcement

- Verified by: Continuous integration test suites executing incremental query validation and cache invalidation assertions.
- Verified by: Static analysis linting rules detecting prohibited direct operating system filesystem calls.
- Verified by: Peer review on changes modifying module resolution signatures or database integration boundaries.
- Violation handling: Automated continuous integration gates reject pull requests containing direct filesystem calls or un-memoized resolution functions.
- Violation handling: Code containing prohibited input/output calls must be refactored to use database-mediated file abstractions before merge approval.
- Exception process: Exceptions for diagnostic or benchmark utilities must be approved by the architecture group and documented with in-code justifications.
