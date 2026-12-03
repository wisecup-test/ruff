---
version: 2
name: d23624be-5124-4753-b9e2-60c84d6c6cf2-adoption-of-strum-for-compile-time-enum-iteration-before-introducing-updating-dependencies-strum-related
description: "Adoption of Strum for Compile-Time Enum Iteration: Before Introducing Updating Dependencies Strum Related"
metadata:
  actual:
    adr_id: d23624be-5124-4753-b9e2-60c84d6c6cf2
    status: accepted
    candidate_group_id: db4f42f2-b1b6-469c-aa5d-81a4ea7f9b2f
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of Strum for Compile-Time Enum Iteration: Before Introducing Updating Dependencies Strum Related

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- The project defines multiple core domain enumerations representing rules, linters, diagnostic codes, docstring styles, and module categorizations that require complete traversal.
- Manual lists of enumeration variants introduce maintenance burdens and desynchronization risks when new variants are added across disparate crates.
- Automated validation suites require exhaustive reflection over all defined variants to assert documentation completeness, naming conventions, and bidirectional serialization.

## Problem Statement

Managing static domain enumerations across large modular systems requires exhaustive iteration for registry lookup, code resolution, and automated verification without introducing fragile, manually synchronized variant arrays.

## Decision

- **R-D23624BE-001** MUST: Before introducing or updating dependencies on Strum or related procedural macro libraries, the consumer MUST inspect the repository dependency manifest and locked resolution artifact to determine the exact resolved library version and verify API compatibility against official documentation.

## Policy Block

In scope:

- Domain enumerations requiring exhaustive traversal, registry reflection, selector resolution, or automated property testing across workspace crates.

Out of scope:

- Open-ended or non-enumerable types, dynamic data models, or external types where procedural macro derives cannot be applied.

## Rationale

- Adopting Strum procedural macros enables declarative, compile-time generation of variant iterators directly on domain enumeration declarations.
- Automated property tests can exhaustively verify invariants, documentation presence, and serialization consistency across every variant without updating test fixtures when variants are added.
- Eliminating manual slice or vector definitions prevents variant omission bugs and reduces cognitive overhead for contributors.

## Consequences

Positive:

- Eliminates boilerplate code and human error associated with maintaining manual lists of enum variants.
- Enables exhaustive automated unit testing, documentation validation, and serialization round-trip guarantees over all domain variants.
- Provides zero-cost static iteration over discrete enum definitions at runtime.

Negative:

- Introduces compile-time procedural macro expansion overhead during build phases.
- Adds an external macro library dependency that must be tracked and kept version-consistent across workspace crates.

## Alternatives

- Manual static array definitions of enum variants (rejected)
  Rejected because: Requires manual synchronization whenever a new enum variant is added or renamed, introducing silent regression risks and maintenance overhead.
  When valid: Valid only in minimal environments where external procedural macro dependencies are strictly forbidden.
- Runtime reflection and dynamic discovery mechanisms (rejected)
  Rejected because: Introduces runtime performance penalties, heap allocations, and fallible runtime lookups for static domain entities.
  When valid: Valid when enum variants are dynamically loaded plugins rather than compiled domain types.

## Risks

- Procedural macro breaking changes or incompatibility across upstream library updates.
  Mitigation: Follow lock-version grounding to ensure the resolved procedural macro version matches the compiler toolchain and documented API contracts.
  Owner: engineering team
- Increased compilation times as the count of macro-derived enumeration variants grows.
  Mitigation: Limit EnumIter derivation to discrete domain enumerations where exhaustive iteration is genuinely required.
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
- Domain enumerations that implement EnumIter should also derive standard structural traits such as Debug, Clone, PartialEq, and Eq to facilitate traversal and comparison.
- Exhaustive test assertions should iterate directly over the enumeration iterator rather than asserting against hardcoded counts, preventing test rot when new variants are introduced.

## Continuation Context

Verify commands:

- Discover the repository build and test runner scripts from the manifest and run the unit test suite verifying enum iteration coverage.
- Discover the repository linter and test command to execute exhaustive enum round-trip and documentation tests.

Accept when:

- All domain enumerations requiring exhaustive traversal derive the EnumIter procedural macro from the Strum library.
- No manually maintained variant arrays or collections exist for domain enumerations implementing EnumIter.
- Repository test suites discover and validate all enum variants through IntoEnumIterator traversal without hardcoded variant lists.

## Enforcement

- Verified by: Automated continuous integration checks executing repository test suites and static analysis linters.
- Verified by: Mandatory peer code review for changes affecting domain enumeration definitions and macro derives.
- Violation handling: Pull requests introducing manual variant lists or omitting EnumIter on traversable domain enumerations are blocked from merging.
- Violation handling: Violations identified in existing code are tracked as technical debt issues for refactoring.
- Exception process: Exceptions require architectural review and explicit justification documented in the pull request explaining why procedural macro derivation is unfeasible.
