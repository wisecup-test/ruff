---
version: 2
name: 917c065c-1845-489c-ab91-965766cbb89d-smallvec-stack-allocated-collection-adoption-for-ast-analysis-developers-discover-dependency-manifest-determine-build
description: "SmallVec Stack-Allocated Collection Adoption for AST Analysis: Developers Discover Dependency Manifest Determine Build"
metadata:
  actual:
    adr_id: 917c065c-1845-489c-ab91-965766cbb89d
    status: accepted
    candidate_group_id: 468a5104-cb35-4e9a-a0dd-accdf31470e3
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/ast/**
      - src/rules/**
---

# SmallVec Stack-Allocated Collection Adoption for AST Analysis: Developers Discover Dependency Manifest Determine Build

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/checkers/ast/**`
- `src/rules/**`

## Context

- Syntax tree traversal and rule evaluation procedures execute across large volumes of syntax nodes in tight visitor loops.
- Transient collections such as diagnostic reports, fix edits, and node annotations typically hold zero or few elements in common-case evaluations.
- Frequent dynamic heap allocations for transient zero-element or single-element collections introduce memory fragmentation and allocator overhead.
- Adopting SmallVec enables storing elements inline on the stack frame while preserving heap reallocation capability when capacity thresholds are exceeded.

## Problem Statement

High-frequency inspection across thousands of syntactic structures in abstract syntax tree analysis generates severe allocator churn when temporary collections, diagnostic lists, and comment groups allocate dynamic heap memory on every node inspection. A bounded stack-allocated collection structure is necessary to avoid heap allocations on hot visitor paths while maintaining dynamic collection capabilities when element counts exceed typical inline capacities.

## Decision

- **R-917C065C-001** MUST: Developers MUST discover the dependency manifest, determine the build tool, inspect the authoritative lock resolution artifact to identify the exact resolved version of SmallVec, and verify that all invoked constructors and methods exist in that exact version documentation prior to implementation.

## Policy Block

In scope:

- Abstract syntax tree checker infrastructure modules and rule inspection routines that accumulate transient collections during traversal passes.
- Rule analysis handlers producing diagnostic lists, comment suppression checks, and syntax annotation inspections.

Out of scope:

- One-off configuration initialization, file loading, and global startup routines executing outside the syntax tree traversal hot path.
- Data pipelines where collection sizes uniformly exceed small inline capacity limits.

Exceptions:

- **EXC-20-001** Interfacing directly with external APIs or boundaries that strictly mandate standard heap-allocated vector signatures.
  Approval: Architecture and Core Engine Team maintainer approval.
  Documentation: Document the boundary requirement in module-level documentation.

## Rationale

- Evidence across rule evaluators and abstract syntax tree checker modules demonstrates consistent adoption of SmallVec for transient collections.
- Stack allocation for common-case element counts eliminates allocator overhead in hot traversal loops without sacrificing dynamic sizing when thresholds are exceeded.
- Standardizing SmallVec usage for transient node analysis provides uniform memory performance across syntax validation rules.

## Consequences

Positive:

- Eliminates heap allocation latency for transient collections that remain within inline stack capacity bounds.
- Improves memory cache locality by placing small collection buffers directly in the executing stack frame.
- Maintains dynamic collection semantics by providing transparent fallback to heap reallocation when collection size exceeds inline bounds.

Negative:

- Increases the stack frame size of syntax visitor methods and rule evaluation handlers in proportion to inline capacity parameters.
- Requires empirical profiling to select inline capacities that minimize heap-spilling without exhausting stack space in deep recursions.

## Alternatives

- Standard dynamically allocated heap vectors (rejected)
  Rejected because: Incurs repeated heap allocation overhead and allocator contention for every transient collection across high-frequency syntax traversal loops.
  When valid: Valid when collection sizes are uniformly large, unbounded, or required to outlive the immediate traversal stack frame across thread boundaries.
- Fixed-size stack arrays without heap-spill capability (rejected)
  Rejected because: Cannot accommodate syntax nodes that occasionally exceed static capacity bounds, risking runtime overflow or requiring artificial item truncation.
  When valid: Valid when element collection sizes are strictly invariant and guaranteed by syntactic grammar definitions.

## Risks

- Excessive inline capacity leading to large stack frames and potential stack overflow during deep recursion.
  Mitigation: Restrict inline capacity parameters to small counts and profile stack consumption during deep recursive syntax visits.
  Owner: Architecture and Core Engine Team
- Frequent heap-spill reallocations if inline capacity is underestimated, degrading traversal efficiency.
  Mitigation: Measure rule execution distributions to calibrate inline capacity to cover the vast majority of node inspection cases.
  Owner: Rule Development Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Profile collection element distribution across syntax rules to select optimal inline capacity parameters prior to defining type signatures.
- Keep SmallVec instances scoped strictly within local visitor and rule functions to ensure prompt deallocation of stack frames.

## Continuation Context

Verify commands:

- # Discover the workspace build runner from the dependency manifest and execute the test suite ${PROJECT_TEST_RUNNER} test
- # Discover the workspace linter from configuration and execute static analysis checks ${PROJECT_LINTER} check

Accept when:

- All abstract syntax tree traversal and linting rule tests pass without regressions.
- Static analysis verification confirms no forbidden dynamic heap vector instantiations on designated hot paths.
- Benchmark evaluations verify zero heap allocation churn for rule execution flows within inline capacity thresholds.

## Enforcement

- Verified by: Continuous integration automated testing and build validation pipelines.
- Verified by: Architectural and peer code review on all rule implementations and syntax tree checker modules.
- Violation handling: Automated continuous integration pipeline failure upon test or static analysis violation.
- Violation handling: Rejection of pull requests introducing unbounded dynamic heap vectors into hot syntax tree inspection routines.
- Exception process: Submit an architectural deviation request detailing external API constraints that preclude SmallVec, requiring maintainer approval before merging.
