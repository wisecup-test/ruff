---
version: 2
name: a7b3d21d-2b7f-4dbc-899a-1688605173db-clone-on-write-string-transformation-with-std-borrow-cow-source-code-normalization-formatting-routines-that
description: "Clone-on-Write String Transformation with std::borrow::Cow: Source Code Normalization Formatting Routines That"
metadata:
  actual:
    adr_id: a7b3d21d-2b7f-4dbc-899a-1688605173db
    status: accepted
    candidate_group_id: 54d0d2c2-9549-4895-bed9-e4b49b94bc41
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Clone-on-Write String Transformation with std::borrow::Cow: Source Code Normalization Formatting Routines That

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/**`

## Context

- Source code formatting pipelines process large volumes of string tokens, comments, and literal values where a significant portion of inputs require no textual changes.
- Unconditional heap allocation of modified strings degrades formatting throughput and increases memory churn across AST visitor passes.
- Static analysis identifies pervasive adoption of clone-on-write abstractions across normalization, comment formatting, and verbatim token handling modules.

## Problem Statement

Source code formatting and normalization routines frequently evaluate strings and tokens that are already canonical, making unconditional string allocation inefficient. An explicit memory management strategy is required to eliminate allocation overhead when inputs remain unchanged while supporting mutation when alterations are necessary.

## Decision

- **R-A7B3D21D-001** MUST: Source code normalization and formatting routines that conditionally modify input slices MUST adopt std::borrow::Cow to return borrowed references when content is unmodified and owned instances only when transformations occur.

## Policy Block

In scope:

- Formatting, normalization, and verbatim token extraction routines that inspect or conditionally modify source text slices.

Out of scope:

- Internal AST visitor traversals that only inspect node structure without producing or transforming textual tokens.

## Rationale

- Static analysis reveals that six distinct formatting and token handling modules consistently rely on std::borrow::Cow to manage string lifecycles.
- Adopting std::borrow::Cow provides zero-copy borrowing for canonical source text while cleanly isolating heap allocations to cases where transformations occur.
- Consistent clone-on-write semantics prevent memory allocation churn during AST visitor traversal and formatting passes.

## Consequences

Positive:

- Eliminates heap allocations for unmodified string slices, comments, and verbatim tokens.
- Provides clear ownership semantics distinguishing borrowed source slices from newly synthesized content.
- Improves overall formatter throughput and reduces memory pressure across high-volume AST traversal.

Negative:

- Downstream consumers must handle enum variant branches when extracting string slices or consuming owned data.
- Slightly more complex type signatures across formatting APIs requiring explicit lifetime propagation.

## Alternatives

- Unconditional owned string allocation for all normalization and formatting routines (rejected)
  Rejected because: Forces heap allocations on every token and string slice regardless of whether changes occurred, causing severe throughput and memory overhead during formatting operations.
  When valid: Valid only in unconstrained script environments where execution throughput and memory footprints are negligible.
- In-place mutable string buffers across all transformation stages (rejected)
  Rejected because: Precludes zero-copy borrowing from immutable source text buffers and complicates ownership across visitor passes and concurrent formatting pipelines.
  When valid: Valid in localized buffer construction where an existing mutable buffer is already owned and recycled.

## Risks

- Accidental conversion of borrowed slices into owned strings negates performance benefits of clone-on-write semantics.
  Mitigation: Write unit tests verifying that unmodified inputs return the borrowed variant rather than prematurely allocating an owned instance.
  Owner: engineering team
- Complex lifetime annotations across nested formatting visitor functions may increase developer cognitive overhead.
  Mitigation: Standardize type aliases and shared return contracts across normalization and formatting modules.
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
- Inspect the repository dependency manifest and lock artifacts to verify standard library feature flags and external iterator utility dependencies before implementation.
- Ensure functions returning clone-on-write instances propagate input lifetimes correctly to avoid unnecessary copying when constructing borrowed variants.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution configuration from the project repository and execute the formatting test suite.
- Run the project static analysis and linting verification commands discovered from the repository configuration to ensure lifetime and borrow correctness.

Accept when:

- All unit and integration tests for string normalization, literal processing, and comment formatting pass without allocation regressions.
- Static analysis and code review verify that transformation interfaces return borrowed references when input slices are unmodified.

## Enforcement

- Verified by: Automated test execution across the workspace test suite in continuous integration.
- Verified by: Peer review during pull requests to verify that transformation functions preserve borrowed variants when inputs remain unmodified.
- Violation handling: Pull requests introducing unconditional owned string allocation where clone-on-write is feasible are blocked during code review.
- Violation handling: Formatting regressions identified through performance profiling trigger refactoring back to clone-on-write abstractions.
- Exception process: Submit an architectural review request detailing why clone-on-write semantics cannot be maintained for a specific transformation routine.
- Exception process: Obtain approval from the formatting infrastructure maintainers before introducing unconditional heap allocations.
