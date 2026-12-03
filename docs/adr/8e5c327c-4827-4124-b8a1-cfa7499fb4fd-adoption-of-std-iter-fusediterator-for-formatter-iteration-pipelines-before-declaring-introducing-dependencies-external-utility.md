---
version: 2
name: 8e5c327c-4827-4124-b8a1-cfa7499fb4fd-adoption-of-std-iter-fusediterator-for-formatter-iteration-pipelines-before-declaring-introducing-dependencies-external-utility
description: "Adoption of std::iter::FusedIterator for Formatter Iteration Pipelines: Before Declaring Introducing Dependencies External Utility"
metadata:
  actual:
    adr_id: 8e5c327c-4827-4124-b8a1-cfa7499fb4fd
    status: accepted
    candidate_group_id: 9e707935-68fa-44ec-84e3-7116a0b87d89
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Adoption of std::iter::FusedIterator for Formatter Iteration Pipelines: Before Declaring Introducing Dependencies External Utility

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/**`

## Context

- The formatting engine performs complex token stream traversal, string normalization, and comment mapping operations that rely heavily on iterator pipelines.
- Combinators such as peeking iterators and chained sequence processors interact with custom iterator types during formatting passes.
- Without an explicit fused contract, calling iteration methods after an iterator yields termination could produce non-deterministic behavior or panic in generic consumers.
- The core standard library provides an explicit marker trait to signal that an iterator remains exhausted indefinitely once it yields a terminal value.

## Problem Statement

Custom iterators in the formatting engine risk violating termination invariants when consumed by lookahead and peeking combinators if their post-exhaustion behavior is undefined or unverified at the type level.

## Decision

- **R-8E5C327C-001** MUST: Before declaring or introducing dependencies on external utility crates or versioned libraries, the consumer MUST inspect the project dependency manifest and authoritative lock artifact to resolve and verify the exact declared version.

## Policy Block

In scope:

- Custom iterator implementations within formatting modules, token traversal utilities, and AST stream processing components.
- Iterator adapters constructed for comment mapping, verbatim token tracking, and lexical normalization.

Out of scope:

- Standard library iterators that inherently implement the fused trait by default.
- One-off closures and generator expressions that are not exposed as named iterator types.

## Rationale

- Enforcing std::iter::FusedIterator on custom iterators provides a type-level contract ensuring predictable terminal behavior across all formatting passes.
- Downstream combinators, including peeking and multi-pass traversal adapters, can safely invoke next after termination without defensive checks or risk of infinite loops.
- Standardizing on this trait aligns internal iterator types with standard library conventions, improving interoperability across formatting components.

## Consequences

Positive:

- Eliminates subtle bugs where exhausted iterators produce unexpected items or panic when polled repeatedly by lookahead adapters.
- Enables compiler optimizations and specialized behaviors in standard library iterator combinators that specialize on the fused trait.
- Clarifies state lifecycle and invariant guarantees for all custom traversal iterators.

Negative:

- Requires implementing additional trait boilerplate for every custom iterator struct authored in the codebase.
- Imposes testing overhead to explicitly verify that post-exhaustion polling conforms to the fused contract.

## Alternatives

- Relying solely on the standard Iterator trait without the FusedIterator marker trait (rejected)
  Rejected because: Leaves post-exhaustion behavior unspecified at the type level, requiring consumers to wrap iterators defensively with fuse adapters.
  When valid: Acceptable for private closures or transient iterator pipelines consumed immediately within a single local function scope.
- Mandating fuse method invocation at consumer call sites instead of trait implementation on custom structs (rejected)
  Rejected because: Shifts the burden of termination safety to consumer call sites, multiplying boilerplate and introducing bugs when callers omit the wrapper.
  When valid: When consuming third-party iterators whose source definitions cannot be modified.

## Risks

- A custom iterator implementation declares std::iter::FusedIterator but fails to maintain the invariant, producing items or panicking after returning None.
  Mitigation: Add unit tests for each custom iterator verifying that multiple calls to next after initial exhaustion consistently return None.
  Owner: engineering team
- Boilerplate fatigue leads contributors to skip implementing the marker trait on newly introduced iterators.
  Mitigation: Enforce trait implementation through code review guidelines and automated static analysis checks.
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
- Implement std::iter::FusedIterator as an empty trait block once the underlying Iterator::next method handles the terminal state transition and subsequent None returns.
- When constructing iterator structs that wrap underlying inner iterators, propagate the fused trait conditionally when the inner iterator also implements std::iter::FusedIterator.

## Continuation Context

Verify commands:

- Discover and run the project test suite targeting formatting modules to verify iterator behavior and post-exhaustion invariants.
- Discover and execute the project static analysis and linting scripts to verify trait conformance across all custom iterator types.

Accept when:

- All discovered test suites execute successfully with zero failures.
- Unit tests for custom iterators demonstrate that subsequent calls to next after initial exhaustion return None.

## Enforcement

- Verified by: Continuous integration workflows executing the project test suites and linter suites.
- Verified by: Peer code review verifying that any new custom Iterator implementation includes the corresponding FusedIterator implementation.
- Violation handling: Merge requests introducing custom iterators that omit std::iter::FusedIterator are blocked during code review until the trait is implemented and tested.
- Exception process: Exceptions must be documented with an architectural justification in code comments explaining why an iterator is inherently non-fusible and approved by a maintainer.
