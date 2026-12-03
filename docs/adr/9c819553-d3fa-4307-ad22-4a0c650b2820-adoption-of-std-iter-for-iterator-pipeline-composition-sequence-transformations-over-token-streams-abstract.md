---
version: 2
name: 9c819553-d3fa-4307-ad22-4a0c650b2820-adoption-of-std-iter-for-iterator-pipeline-composition-sequence-transformations-over-token-streams-abstract
description: "Adoption of std::iter for Iterator Pipeline Composition: Sequence Transformations Over Token Streams Abstract"
metadata:
  actual:
    adr_id: 9c819553-d3fa-4307-ad22-4a0c650b2820
    status: accepted
    candidate_group_id: 28dabd27-b88e-479f-b2fd-a6500c6366ad
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# Adoption of std::iter for Iterator Pipeline Composition: Sequence Transformations Over Token Streams Abstract

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/rules/**`

## Context

- Rule evaluation and syntax analysis require frequent sequential inspection, filtering, and normalization of syntax nodes and token streams.
- Instantiating intermediate collections during syntax tree traversal introduces heap allocation churn and reduces execution throughput in high-frequency analysis loops.
- Standardizing on iterator combinators allows composable and declarative processing pipelines that integrate cleanly across syntax and semantic analysis modules.

## Problem Statement

High-throughput syntax analysis requires inspecting, transforming, and filtering sequence streams without paying the memory and latency costs of allocating temporary collections at each transformation step.

## Decision

- **R-9C819553-001** SHOULD: Sequence transformations over token streams and abstract syntax nodes SHOULD prefer lazy iterator adapters such as chain, filter_map, and flat_map to maintain single-pass evaluation characteristics.

## Policy Block

In scope:

- Sequence transformations, AST traversals, and token stream evaluations across rule validation modules.
- Categorization routines and import sorting checks processing multi-element sequence collections.

Out of scope:

- Performance-critical inner loops where compiler auto-vectorization requires direct indexed slice access.
- Complex graph traversals that require non-linear backtracking or cyclic state tracking.

Exceptions:

- **EXC-20-001** Direct indexed access demonstrates measurable performance advantages in designated microbenchmarks.
  Approval: Architecture Review Board or Module Maintainer
  Documentation: Document benchmark results and rationale in inline comments adjacent to the imperative loop.

## Rationale

- Empirical code patterns demonstrate repeated reliance on std::iter across multiple rule implementations to avoid intermediate collection allocations.
- Iterator pipelines provide declarative, lazy evaluation semantics that align with static analysis requirements where evaluation stops at the earliest violation.
- Standardizing sequence operations on iterator interfaces guarantees composability across heterogeneous syntax and semantic model types.

## Consequences

Positive:

- Eliminates redundant heap allocations during syntax inspection passes.
- Enables short-circuiting logic that terminates processing immediately upon detecting rule violations.
- Produces consistent and composable sequence evaluation patterns across diverse rule implementations.

Negative:

- Complex iterator chains can result in deeply nested concrete types that increase compilation times.
- Debugging iterator pipeline execution requires inspecting individual adapter closures rather than inspecting intermediate collection state.

## Alternatives

- Imperative loops with mutable accumulator collections (rejected)
  Rejected because: Introduces repeated heap allocation overhead and increases boilerplate mutable state tracking across abstract syntax tree traversal logic.
  When valid: Valid when complex state machines or irregular loop strides prevent clean iterator adapter composition.
- Recursive visitor patterns with callback handlers (rejected)
  Rejected because: Incurs additional call-stack overhead and complicates early termination logic compared to pull-based iterator streams.
  When valid: Valid when navigating arbitrary deep non-uniform tree structures requiring full traversal without early termination.

## Risks

- Excessive iterator combinator nesting leading to bloated binary size from monomorphization.
  Mitigation: Profile binary artifacts and introduce dynamic dispatch boundaries on non-hot paths when monomorphization costs exceed latency gains.
  Owner: Architecture and Core Performance Team
- Unintended multiple iterations over lazy sequences causing redundant traversal work.
  Mitigation: Ensure shared sequences are materialized or structured as single-pass consumers through automated linter enforcement.
  Owner: Linter Rule Development Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Construct iterator pipelines using composable adapters such as filter_map and chain to facilitate single-pass processing.
- Evaluate iterator termination conditions early in the pipeline to avoid downstream processing of discarded syntax elements.

## Continuation Context

Verify commands:

- Discover and execute the repository test suite to verify that rule logic using iterator pipelines maintains behavioral parity.
- Run the project linting and static verification checks to confirm compliance with iterator composition constraints.
- Execute project benchmark suites to ensure sequence processing maintains expected memory allocation and execution latency thresholds.

Accept when:

- All unit and integration tests across rule modules pass without regressions.
- Static analysis checks confirm sequence transformations adhere to pipeline rules without redundant intermediate allocations.
- Benchmark evaluations demonstrate zero regression in execution throughput and memory consumption across rule evaluation passes.

## Enforcement

- Verified by: Automated continuous integration test and lint validation workflows.
- Verified by: Peer code review focusing on syntax tree traversal constructs and collection allocations.
- Violation handling: Automated continuous integration pipeline failure upon detecting unapproved intermediate collection instantiations in rule evaluation paths.
- Violation handling: Code review rejection for pull requests introducing non-compliant mutable traversal loops.
- Exception process: Submit an architectural exception request accompanied by performance profiling data demonstrating the necessity of imperative or alternative collection structures.
- Exception process: Obtain formal approval from module maintainers before merging code that diverges from iterator pipeline patterns.
