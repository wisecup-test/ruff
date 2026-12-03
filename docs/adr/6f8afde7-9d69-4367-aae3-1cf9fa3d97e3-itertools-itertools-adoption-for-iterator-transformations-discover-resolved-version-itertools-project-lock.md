---
version: 2
name: 6f8afde7-9d69-4367-aae3-1cf9fa3d97e3-itertools-itertools-adoption-for-iterator-transformations-discover-resolved-version-itertools-project-lock
description: "itertools::Itertools Adoption for Iterator Transformations: Discover Resolved Version Itertools Project Lock"
metadata:
  actual:
    adr_id: 6f8afde7-9d69-4367-aae3-1cf9fa3d97e3
    status: accepted
    candidate_group_id: 4a537e1b-4b4b-4ac6-96ea-8ab01f960fd2
    evidence:
      source: deep
  scope:
    root: crates/ruff_notebook
    paths:
      - src/**
---

# itertools::Itertools Adoption for Iterator Transformations: Discover Resolved Version Itertools Project Lock

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_notebook`

Applies to:
- `src/**`

## Context

- Notebook and cell modeling modules require consistent sequence transformation and iteration capabilities when managing cell boundaries, source maps, and index offsets.
- The core codebase standardizes on itertools::Itertools iterator adapters to provide composable operations across collection pipelines without manual loop indexing.
- Centralizing sequence logic on shared iterator combinators maintains readability across multi-cell parsing and formatting routines.

## Problem Statement

Manipulating multi-cell notebook structures, source indices, and text offsets requires sequence transformation patterns that go beyond standard iterator combinators. Without a standardized iterator adapter library, individual modules risk implementing redundant, error-prone manual loops and intermediate allocations that degrade performance and readability.

## Decision

- **R-6F8AFDE7-001** MUST: MUST discover the resolved version of itertools in the project lock artifact and verify that all invoked methods exist in that version before implementation.

## Policy Block

In scope:

- Source code modules performing sequence transformation, cell partitioning, index calculation, and iterator composition across notebook data structures.

Out of scope:

- Single-element lookups, trivial loops natively supported by the standard iterator trait, and performance-critical inner loops where compiler vectorization requires direct slicing.

## Rationale

- Adopting itertools::Itertools provides declarative, composable iterator adapters that eliminate boilerplate code across notebook parsing and cell management pipelines.
- Standardizing on a single iterator extension library avoids fragmented helper implementations and ensures uniform data transformation patterns across modules.
- Evidence from core notebook and cell abstractions confirms repeated reliance on itertools::Itertools for clean, chainable collection processing.

## Consequences

Positive:

- Cleaner and more declarative sequence transformation pipelines across cell and notebook data models.
- Reduction of bespoke looping boilerplate and custom iterator helper utilities.
- Improved readability and maintainability for complex multi-cell index transformations.

Negative:

- Introduces an external library dependency across foundational data processing components.
- Overuse of complex iterator chains can increase compilation times and complicate stack traces during debugging.

## Alternatives

- Standard Library Iterator Trait Exclusively (rejected)
  Rejected because: The standard library iterator trait lacks advanced combinators required for complex grouping, chunking, and multi-sequence transformations, necessitating repetitive custom helper functions.
  When valid: When sequence transformations require only basic mapping, filtering, and folding operations.
- Handwritten Imperative Loops and Custom Utility Traits (rejected)
  Rejected because: Imperative loops increase mutable state, elevate cyclomatic complexity, and lead to duplicated traversal algorithms across separate modules.
  When valid: When extreme micro-optimization requires manual loop unrolling or specialized memory layout access.

## Risks

- Deeply nested iterator adapter chains may degrade compilation latency and obscure runtime performance bottlenecks.
  Mitigation: Profile transformation pipelines and enforce refactoring into intermediate typed stages when iterator depth exceeds maintainability thresholds.
  Owner: engineering team
- Breaking changes in future upstream releases of the iterator adapter library could affect dependent modules.
  Mitigation: Ensure dependency versions are locked and verified through automated continuous integration pipelines.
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
- Scope imports of itertools::Itertools locally within transformation functions or module headers where sequence manipulation is executed.
- Profile memory and allocation behavior when chaining multiple adapter methods to verify that intermediate buffers are allocated only when strictly required by public contracts.

## Continuation Context

Verify commands:

- Discover and run the project test runner to execute unit and round-trip tests covering notebook and cell transformations.
- Discover and execute the project linter and static analyzer to ensure compliance with import conventions and iterator usage standards.

Accept when:

- All unit and round-trip test suites validate successfully with zero test failures.
- Static analysis checks pass with zero warnings regarding iterator usage or missing trait imports.

## Enforcement

- Verified by: Continuous integration test execution and automated static analysis checks.
- Verified by: Peer code review verifying adherence to iterator composition standards and absence of redundant loop utilities.
- Violation handling: Pull requests introducing redundant manual iteration logic or duplicate external iterator libraries will be blocked during code review.
- Violation handling: Continuous integration failures on linting or testing checks block merge approval.
- Exception process: Exceptions for performance-critical inner loops must be submitted with benchmark evidence and documented in the code module review.
