---
version: 2
name: ff9ebb76-3e7d-4bda-b247-1086d3028ffc-adoption-of-itertools-for-iterator-transformations-and-combinators-modules-requiring-advanced-sequence-transformations-multi
description: "Adoption of itertools for Iterator Transformations and Combinators: Modules Requiring Advanced Sequence Transformations Multi"
metadata:
  actual:
    adr_id: ff9ebb76-3e7d-4bda-b247-1086d3028ffc
    status: accepted
    candidate_group_id: 8e530b19-6ab3-45a8-a000-9de7cd02bca4
    evidence:
      source: deep
  scope:
    root: crates/ruff_workspace
    paths:
      - src/**
---

# Adoption of itertools for Iterator Transformations and Combinators: Modules Requiring Advanced Sequence Transformations Multi

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_workspace`

Applies to:
- `src/**`

## Context

- The workspace requires extensive sequence manipulation, including rule set deduplication, configuration merging, and deterministic file hierarchy resolution.
- Core language iterator primitives provide foundational mapping and filtering capabilities but lack convenient declarative combinators for sorting, batching, and advanced aggregations.
- Prior implementations risked proliferation of imperative nested loops and unnecessary intermediate heap allocations to achieve multi-step transformations.
- Adopting the itertools crate provides a standardized, well-tested vocabulary of extension combinators that integrate directly with existing iterator chains.

## Problem Statement

Manipulating configuration rulesets and filesystem paths requires expressive and deterministic collection processing. Standard iterator interfaces necessitate verbose imperative loops or intermediate memory allocations to perform common operations such as in-pipeline sorting and stream flattening. Without a shared utility library, individual modules risk implementing divergent and potentially inefficient data transformation logic.

## Decision

- **R-FF9EBB76-001** MUST: Modules requiring advanced sequence transformations, multi-stage sorting, or stream grouping beyond standard iterator primitives MUST adopt the itertools library rather than implementing ad-hoc collection accumulators.

## Policy Block

In scope:

- Workspace data structures, configuration parsing routines, and path resolution pipelines requiring non-trivial collection manipulation
- Internal modules performing multi-element sequencing, sorting, or grouping operations

Out of scope:

- Performance-critical inner loops where specialized zero-allocation data structures or custom indexing algorithms are strictly benchmarked
- Simple iterator chains that can be expressed completely using core language standard library iterator methods

## Rationale

- Adopting itertools provides a declarative, expressive fluent API that reduces boilerplate across configuration and resolver modules.
- Standardizing on the Itertools extension trait allows stream operations like in-flight sorting to execute cleanly without manual vector staging.
- The library is an industry-standard, lightweight dependency with zero transitive overhead that aligns with idioms in high-performance sequence evaluation.

## Consequences

Positive:

- Clearer, more readable transformation pipelines that replace imperative loop logic with declarative method chains.
- Consistent data transformation conventions across workspace modules handling configuration and resolution.
- Reduced boilerplate and eliminated redundant intermediate vector allocations during sequence formatting.

Negative:

- Introduces an external dependency that must be maintained, audited, and locked across the workspace.
- Potential for slight binary footprint growth if rarely used combinators are imported across multiple modules.

## Alternatives

- Rely solely on standard library iterator methods and imperative accumulator loops (rejected)
  Rejected because: Results in verbose boilerplate code, inconsistent accumulator implementations, and unnecessary intermediate collection allocations for operations like sorting.
  When valid: Valid when eliminating all third-party dependencies is a strict operational requirement.
- Implement proprietary in-house iterator combinator helper functions within a common workspace utility module (rejected)
  Rejected because: Increases ongoing maintenance overhead and replicates well-tested industry-standard combinators without added domain value.
  When valid: Valid when proprietary optimization guarantees or non-standard memory layouts are mandatory.

## Risks

- Developers might overuse complex combinator chains where simpler standard iterator methods or imperative code would be more legible.
  Mitigation: Establish code review guidelines that favor readability and limit chained combinator complexity to clear transformations.
  Owner: Engineering Team
- Ungrounded dependency updates could introduce breaking semantic changes in collection sequencing.
  Mitigation: Enforce strict dependency manifest locking and verification of resolved lock artifacts during build workflows.
  Owner: Platform Engineering

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Bring the Itertools trait into scope within the narrowest module scope possible to avoid naming collisions with standard iterator methods.
- Profile complex iterator pipelines using project profiling tools when transformations operate on high-throughput or latency-sensitive paths.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution script from the repository manifest and execute the test suite covering collection transformations.
- Inspect the project configuration to identify and run the static analysis and linting verification suite.

Accept when:

- All unit and integration tests executing collection manipulation pipelines pass without errors or regressions.
- Static analysis checks verify that the Itertools trait is imported and utilized in compliance with workspace dependency policies.

## Enforcement

- Verified by: Automated continuous integration checks executing workspace compilation and unit tests.
- Verified by: Peer code review evaluating sequence transformation ergonomics and appropriate combinator usage.
- Violation handling: Code review rejection for ad-hoc reinvented combinators or redundant intermediate allocations where established combinators apply.
- Violation handling: Build failures if unresolved dependency references or version mismatches occur.
- Exception process: Submit an architectural review request with benchmark results demonstrating performance necessity before implementing custom iterator accumulators.
