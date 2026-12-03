---
version: 2
name: da14f773-136f-4f79-b49c-1c71cd29660b-ty-module-resolver-incremental-query-contract-adoption-before-implementing-integrations-versioned-dependencies-declared
description: "ty_module_resolver Incremental Query Contract Adoption: Before Implementing Integrations Versioned Dependencies Declared"
metadata:
  actual:
    adr_id: da14f773-136f-4f79-b49c-1c71cd29660b
    status: accepted
    candidate_group_id: 0e98f82d-f5dd-4798-b3fc-5af7947c869d
    evidence:
      source: deep
  scope:
    root: crates/ty_module_resolver
    paths:
      - src/**
---

# ty_module_resolver Incremental Query Contract Adoption: Before Implementing Integrations Versioned Dependencies Declared

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_module_resolver`

Applies to:
- `src/**`

## Context

- Static analysis and language tooling require deterministic, high-performance module resolution that operates across workspace roots, standard libraries, and external packages.
- Direct filesystem access during resolution introduces non-deterministic I/O and circumvents memoization, causing widespread cache invalidation across dependent compilation queries.
- Adopting the ty_module_resolver public contract decouples resolution operations from raw storage through an incremental database query interface.
- Centralizing module path arithmetic, stub resolution order, and glob matching within a unified crate contract prevents divergent resolution behaviors across analysis consumers.

## Problem Statement

Direct filesystem inspection and ad-hoc module path resolution lead to unpredictable query cache invalidation, duplicate path canonicalization logic, and divergent import resolution across different language analysis passes. Downstream subsystems require a standardized, incremental public contract that encapsulates search path ordering, stub precedence, and module discovery without directly coupling consumers to low-level filesystem abstractions or storage implementations.

## Decision

- **R-DA14F773-001** MUST: Before implementing integrations with versioned dependencies declared in the project manifest, consumers MUST inspect the repository dependency lock artifact to verify the exact resolved version and adhere to its published API contract.

## Policy Block

In scope:

- All components and subsystems requiring Python module resolution, path discovery, or module listing.
- Database implementations supplying system and file storage context for language tooling.

Out of scope:

- Low-level system abstractions providing pure filesystem primitives independent of module semantics.
- AST parsing and lexical analysis routines that do not resolve cross-file import dependencies.

## Rationale

- Grounding module resolution within the ty_module_resolver contract ensures that resolution results are memoized inside incremental database queries, preventing redundant filesystem I/O across analysis stages.
- Encapsulating search path precedence and stub file rules inside dedicated types guarantees consistent resolution semantics across first-party, standard library, and third-party packages.
- Defining resolution over the Db trait allows test suites to substitute mock storage implementations without altering production resolution code.

## Consequences

Positive:

- Ensures consistent module and stub resolution across all compiler and language server queries.
- Maximizes incremental memoization by tracking fine-grained module dependencies inside database queries.
- Decouples resolution logic from the underlying storage layer, simplifying testing with in-memory filesystems.

Negative:

- Requires host database structures to implement the Db trait and maintain search path state.
- Introduces query abstraction overhead compared to direct, unchecked filesystem access.

## Alternatives

- Direct Filesystem Probing (rejected)
  Rejected because: Direct filesystem probes bypass incremental dependency tracking, cause excessive system calls, and lead to divergent resolution behaviors across consumers.
  When valid: Only in standalone scripting utilities where incremental compilation and caching are unnecessary.
- Global Static Cache for Resolved Modules (rejected)
  Rejected because: Global static caches prevent fine-grained cache invalidation upon individual file modifications and create concurrency bottlenecks in multi-threaded environments.
  When valid: In single-threaded batch compilers with immutable input files.

## Risks

- Misconfigured search path settings can cause module resolution failures across multiple dependent queries.
  Mitigation: Enforce explicit strategy handling through MisconfigurationStrategy implementations when constructing search paths.
  Owner: engineering team
- Excessive query granularity could increase memory footprint for large multi-package workspaces.
  Mitigation: Maintain coarse search path inputs and batch directory listings through memoized list queries.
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
- Host database implementations must provide access to storage, files, and search paths by implementing the required database traits.
- Construct search paths using settings builders with appropriate fallback strategies before executing resolution queries.

## Continuation Context

Verify commands:

- Inspect the repository manifest to determine the workspace test runner and execute the module resolution test suite.
- Run the project contract verification checks to validate public API export compliance.

Accept when:

- All module resolution unit and integration tests execute successfully within the database harness.
- Public interfaces adhere to defined query contracts without exposing internal resolution details.

## Enforcement

- Verified by: Continuous integration test pipelines executing the full database query verification suite.
- Verified by: Automated contract checks that detect unapproved public interface modifications.
- Violation handling: Direct filesystem access in module resolution paths triggers build failures and code review rejection.
- Violation handling: Unauthorized public API changes must be reverted or submitted through an architectural review.
- Exception process: Exceptions requiring custom resolution bypasses must be submitted to the architecture review board with performance justification.
