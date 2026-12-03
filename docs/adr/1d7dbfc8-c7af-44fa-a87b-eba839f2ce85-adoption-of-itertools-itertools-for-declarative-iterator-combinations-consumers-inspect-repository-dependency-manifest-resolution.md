---
version: 2
name: 1d7dbfc8-c7af-44fa-a87b-eba839f2ce85-adoption-of-itertools-itertools-for-declarative-iterator-combinations-consumers-inspect-repository-dependency-manifest-resolution
description: "Adoption of itertools::Itertools for Declarative Iterator Combinations: Consumers Inspect Repository Dependency Manifest Resolution"
metadata:
  actual:
    adr_id: 1d7dbfc8-c7af-44fa-a87b-eba839f2ce85
    status: accepted
    candidate_group_id: b4785fd7-d0e1-4620-99bb-ce12f6ceded3
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of itertools::Itertools for Declarative Iterator Combinations: Consumers Inspect Repository Dependency Manifest Resolution

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- Static analysis rules, syntax checkers, and diagnostic transformation routines frequently process structured sequences of syntax nodes, tokens, and source edits requiring non-trivial traversal logic.
- Standard iterator interfaces lack native combinators for multi-element sliding windows, Cartesian products, unique filtering by key, and multi-peek operations.
- Hand-written nested loops and manual index bookkeeping introduce mutable state, increase cognitive overhead, and heighten the risk of boundary and off-by-one errors during syntax tree inspection.
- The project has standardized across rule checking and fix application modules on extending standard iterator chains with specialized combinator capabilities.

## Problem Statement

Syntax tree inspection and lint rule validation frequently require multi-element sequence operations such as pairwise comparison of operands, grouping of consecutive tokens, and deduplication of diagnostic edits. Relying on manual indexing or ad-hoc intermediate buffer allocations degrades performance and introduces subtle indexing defects, while relying solely on baseline iterator capabilities leads to verbose and fragmented traversal logic across rule modules.

## Decision

- **R-1D7DBFC8-001** MUST: Consumers MUST inspect the repository dependency manifest and resolution lock artifact to establish the exact locked version of the itertools library and verify API availability against official documentation before implementation.

## Policy Block

In scope:

- Lint rule implementations analyzing expression trees, token streams, or statement sequences.
- Diagnostic fix generation and source edit consolidation routines.
- Checker modules validating structural code patterns and syntax constructs.

Out of scope:

- Single-pass linear operations directly supported by baseline standard library iterator methods.
- Performance-critical inner loops where profiling demonstrates that specific iterator adapter composition prevents compiler vectorization.

Exceptions:

- **EXC-20-001** A high-throughput hot path exhibits measurable overhead from nested iterator adapter state and a manual loop provides verified performance improvement.
  Approval: Architecture review sign-off accompanied by comparative benchmark evidence.
  Documentation: Document benchmark results and traversal rationale directly above the manual traversal loop.

## Rationale

- Importing Itertools establishes a uniform, idiomatic vocabulary for sequence processing across dozens of independent lint rules and analysis modules.
- Combinator-based iteration eliminates mutable loop counters and slice indexing, significantly reducing off-by-one errors and out-of-bounds panics during AST inspection.
- Lazy evaluation patterns provided by Itertools minimize transient heap allocations during diagnostic rule evaluations.

## Consequences

Positive:

- Reduces boilerplate and code duplication across syntax tree traversal implementations.
- Enforces declarative, readable sequence transformations that cleanly express analytical intent.
- Lowers defect probability in complex token and node ordering logic by eliminating manual index bookkeeping.

Negative:

- Extensive combinator composition can lead to deeply nested iterator types that complicate compiler diagnostics during type inference failures.
- Injudicious use of multi-pass or buffering combinators can introduce unintended memory allocations if lazy streaming semantics are misunderstood.

## Alternatives

- Manual imperative loop constructs and index arithmetic (rejected)
  Rejected because: Manual indexing requires verbose mutable state management, increases cyclomatic complexity, and repeatedly introduces edge-case defects across diverse rule implementations.
  When valid: Valid only in micro-benchmarked hot paths where compiler optimization fails to inline multi-layered iterator adapters.
- Standard library iterator methods exclusively with intermediate collection allocations (rejected)
  Rejected because: Baseline iterator interfaces lack higher-order combinators for pairwise and grouped traversals, necessitating repeated heap allocations into temporary collections to simulate missing capabilities.
  When valid: Valid when processing strictly linear single-element streams requiring no windowing, pairing, or complex grouping.

## Risks

- Developers unfamiliar with specific adapter semantics may inadvertently consume buffered iterators, leading to excessive memory consumption.
  Mitigation: Require code review verification of iterator laziness and provide shared architectural guidance on streaming versus buffering adapters.
  Owner: Engineering Team
- Complex chained adapter expressions may degrade compile times through extensive monomorphization across numerous rule modules.
  Mitigation: Encourage isolating discrete sequence transformations into helper functions and monitor build metrics.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Bring the Itertools trait into scope within rule and checker modules to expose extension methods on any type implementing the standard iterator contract.
- Prioritize single-pass streaming adapters over buffering adapters to maintain low memory overhead during continuous inspection passes.

## Continuation Context

Verify commands:

- Discover the project build and test runner from the repository configuration and execute the complete test suite to ensure all rule and checker implementations pass verification.
- Execute the repository static analysis and linting verification pipeline to detect any unidiomatic loops or unused iterator imports.

Accept when:

- All unit and integration tests across rules, checkers, and diagnostic fix engines compile and pass without regressions.
- No manual index arithmetic or redundant intermediate collection allocations exist where Itertools combinators provide equivalent declarative functionality.

## Enforcement

- Verified by: Automated continuous integration pipelines validating test suites and linting checks.
- Verified by: Peer code review verifying adherence to declarative iterator combinator conventions.
- Violation handling: Pull requests containing manual index loops or unnecessary intermediate allocations for standard combinator patterns must be revised prior to merge approval.
- Exception process: Submit an architecture exception request with accompanying memory and execution benchmark profiles demonstrating why combinator composition is insufficient for the specific hot path.
