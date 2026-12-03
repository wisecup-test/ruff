---
version: 2
name: de663143-db25-4178-b187-37dd55242004-adoption-of-itertools-itertools-for-extended-iterator-combinators-components-performing-multi-step-sequence-transformations
description: "Adoption of itertools::Itertools for Extended Iterator Combinators: Components Performing Multi Step Sequence Transformations"
metadata:
  actual:
    adr_id: de663143-db25-4178-b187-37dd55242004
    status: accepted
    candidate_group_id: e53ca2e0-fa81-45a7-90bc-a95e9250e3ab
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/comments/**
      - src/string/**
---

# Adoption of itertools::Itertools for Extended Iterator Combinators: Components Performing Multi Step Sequence Transformations

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/comments/**`
- `src/string/**`

## Context

- Formatting syntax trees, comment streams, and string tokens requires complex multi-element sequence transformations.
- Standard library iterator adapters do not provide specialized operations like multi-element peeking, grouping, or interspersed joining without intermediate collection allocations.
- Multiple formatting modules independently require declarative sequence combinators to maintain clean AST processing pipelines.

## Problem Statement

Formatting abstract syntax trees, docstrings, and comment tokens requires multi-step sequence transformations. Implementing these with imperative loops and manual index accounting introduces boilerplate, mutable intermediate state, and potential off-by-one errors. Standard library iterator adapters lack higher-level combinators necessary to express these transformations declaratively.

## Decision

- **R-DE663143-001** MUST: Components performing multi-step sequence transformations MUST import and use the itertools::Itertools trait rather than implementing custom imperative accumulator loops.

## Policy Block

In scope:

- All formatting pipeline components, comment processors, and token stream transformations requiring sequence combinators.

Out of scope:

- Basic sequence transformations where standard library iterator adapters satisfy requirements without extra combinators.

## Rationale

- Adoption of itertools::Itertools provides expressive combinators that eliminate repetitive imperative accumulation patterns.
- Declarative iterator pipelines improve readability and simplify reasoning about AST and token stream state transitions.
- Consolidating sequence manipulation on a standardized trait avoids divergent custom iterator utilities across formatting passes.

## Consequences

Positive:

- Establishes a uniform, declarative idiom for sequence transformations across string and comment formatting modules.
- Eliminates manual index accounting and reduces mutable accumulator boilerplate.
- Enables lazy iterator evaluation to minimize intermediate heap allocations.

Negative:

- Introduces an external dependency that must be maintained and tracked against the repository lock artifact.
- Complex iterator chains may increase cognitive overhead for developers unfamiliar with functional combinator pipelines.

## Alternatives

- Standard library iterator combinators only (rejected)
  Rejected because: The standard library lacks specialized combinators such as multi-peek, interspersing, and sequence grouping, forcing repetitive imperative accumulator loops.
  When valid: When sequence transformations require only basic mapping, filtering, and standard fold operations.
- Handcrafted imperative loops with mutable intermediate buffers (rejected)
  Rejected because: Manual index manipulation and mutable accumulation introduce boilerplate and increase the risk of boundary indexing errors.
  When valid: When tight, performance-critical inner loops demonstrate measurable regressions under iterator combinator abstractions during profiling.

## Risks

- Deeply nested or excessive iterator chains can degrade code readability and complicate debugging.
  Mitigation: Enforce code review guidelines to decompose overly complex iterator pipelines into intermediate variables or helper methods.
  Owner: engineering team
- Unverified trait method usage across varying dependency versions may introduce API incompatibility.
  Mitigation: Verify the exact resolved dependency version in the repository lock artifact prior to adopting new trait methods.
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
- Import the itertools::Itertools trait at module boundaries where sequence processing operations require extended combinators.
- Structure long iterator transformation pipelines with intermediate named bindings when closure nesting impedes readability.

## Continuation Context

Verify commands:

- Discover and execute the project test runner to validate sequence formatting and comment transformation test suites.
- Execute the project static analysis and linting verification checks across all workspace modules.

Accept when:

- All unit and snapshot test suites across formatting and comment processing modules pass without regressions.
- Static analysis checks and compiler passes complete with zero warnings or errors.

## Enforcement

- Verified by: Automated test suites and static analysis checks executed during continuous integration.
- Verified by: Peer code review validating adherence to declarative iterator combinators over imperative accumulator loops.
- Violation handling: Pull requests introducing duplicate custom iterator helpers or bypassing lock artifact verification are rejected during review.
- Exception process: Exceptions require documented profiling evidence demonstrating iterator abstraction overhead, submitted for architectural review.
