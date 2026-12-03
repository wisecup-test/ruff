---
version: 2
name: 671fed8b-429d-4d99-940f-1ca26a1cb9f4-adopt-itertools-for-iterator-combinators-and-sequence-transformation-modules-implementing-collection-aggregation-grouping-complex
description: "Adopt itertools for Iterator Combinators and Sequence Transformation: Modules Implementing Collection Aggregation Grouping Complex"
metadata:
  actual:
    adr_id: 671fed8b-429d-4d99-940f-1ca26a1cb9f4
    status: accepted
    candidate_group_id: 1cfc3af6-b75c-41e3-b852-983acfc0ab96
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# Adopt itertools for Iterator Combinators and Sequence Transformation: Modules Implementing Collection Aggregation Grouping Complex

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_dev`

Applies to:
- `src/**`

## Context

- Code generation, documentation synthesis, and rule table construction require sequence manipulation including grouping, sorting, deduplication, and formatted joining across collections.
- Standard language iterator constructs provide fundamental operations but lack higher-order convenience combinators for complex multi-element transformations.
- Adopting a standardized external iteration library avoids repetitive boilerplate and custom helper implementations across generator modules.
- Repository modules demonstrate consistent adoption of the itertools::Itertools extension trait to provide declarative collection pipelines.

## Problem Statement

Code generation utilities frequently require multi-step sequence transformations such as grouping rule definitions, formatting structured tables, and joining text blocks. Implementing bespoke procedural loops for these operations increases boilerplate, degrades readability, and duplicates collection manipulation logic across distinct generator modules. The project requires a uniform, declarative iterator extension library to streamline complex sequence operations while maintaining performance and idiomatic functional design.

## Decision

- **R-671FED8B-001** SHOULD: Modules implementing collection aggregation, grouping, or complex joining SHOULD utilize itertools::Itertools fluent extension methods rather than writing manual imperative accumulation loops.

## Policy Block

In scope:

- Modules performing sequence transformation, code generation, rule aggregation, or formatted text synthesis
- Components processing iterator streams that require combinators absent from the standard iterator interface

Out of scope:

- Performance-critical inner execution loops where zero-abstraction standard iteration or specialized indexing is mandatory
- Simple sequence operations natively supported by standard library iterator methods without additional combinators

## Rationale

- Importing itertools::Itertools extends standard iterator pipelines with declarative combinators, reducing procedural boilerplate across generation routines.
- Standardizing on a single established sequence transformation library prevents divergent ad-hoc iteration helper functions from proliferating across modules.
- Fluent combinators enhance expressiveness and readability when structuring rule definitions, table rows, and configuration option documentation.

## Consequences

Positive:

- Reduces repetitive collection transformation and string assembly boilerplate in generator pipelines.
- Provides a consistent, expressive functional API for complex sorting, grouping, and joining operations.
- Decreases surface area for custom iterator utility maintenance and associated edge-case defects.

Negative:

- Introduces an external library dependency that must be maintained and tracked across repository manifests.
- Overuse of complex combinator chains can obscure control flow and complicate step-by-step debugging compared to explicit loops.

## Alternatives

- Implement custom ad-hoc accumulation functions and procedural loops within each generator module (rejected)
  Rejected because: Increases code duplication, maintenance overhead, and defect potential across distinct code generation components.
  When valid: Valid only in environments where external third-party dependencies are strictly prohibited.
- Rely solely on built-in standard library iterator methods (rejected)
  Rejected because: Standard iterator interfaces lack higher-order combinators such as grouping, multi-peek, and formatted joins, forcing verbose manual collector allocations.
  When valid: Valid when sequence operations require only basic mapping, filtering, or simple folding.

## Risks

- Deeply nested or non-idiomatic iterator combinator pipelines may degrade compilation diagnostics or code clarity.
  Mitigation: Refactor overly complex iterator chains into discrete intermediate named bindings with explicit type annotations.
  Owner: engineering team
- Dependency version drift between workspace crates if resolution manifests become desynchronized.
  Mitigation: Verify dependency versions against workspace-level lock artifacts during continuous integration validation.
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
- Import the itertools::Itertools trait into the local scope of generator modules where sequence extension combinators are required.
- Ensure iterator expressions remain lazy until evaluation is required by terminal collectors or formatting sinks.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution command from repository manifests and run the test suite to verify code generation passes.
- Discover and run the project code linter and formatting checks to confirm adherence to iterator usage conventions.

Accept when:

- The project test suite passes with all generator outputs verified as up to date.
- No compilation errors or unresolved symbol warnings occur when invoking itertools::Itertools combinators.

## Enforcement

- Verified by: Continuous integration test suite executions verifying generator outputs match expected artifacts.
- Verified by: Peer code reviews auditing iterator pipeline readability and proper trait scoping.
- Violation handling: Pull requests introducing redundant custom iterator helpers or failing generator checks are blocked from merging.
- Violation handling: Non-compliant iteration patterns must be refactored to standard itertools combinators prior to approval.
- Exception process: Propose an architectural amendment to the engineering team detailing why built-in or custom iteration is strictly required over the shared library.
