---
version: 2
name: edc36f7c-2e5e-46d1-8ff1-b5c58a7192e1-ruff-text-size-textlen-adoption-for-type-safe-text-measurement-components-integrating-range-based-abstractions-coordinate
description: "ruff_text_size::TextLen Adoption for Type-Safe Text Measurement: Components Integrating Range Based Abstractions Coordinate"
metadata:
  actual:
    adr_id: edc36f7c-2e5e-46d1-8ff1-b5c58a7192e1
    status: accepted
    candidate_group_id: 07104e2a-2779-4f05-b888-87a32bdc8391
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# ruff_text_size::TextLen Adoption for Type-Safe Text Measurement: Components Integrating Range Based Abstractions Coordinate

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/rules/**`

## Context

- Syntax tree inspection and lint rule validation require precise measurement of text spans, token boundaries, and string lengths across source code.
- Using primitive numerical types or raw byte indexing leads to index out-of-bounds panics, offset calculation discrepancies, and multi-byte character slicing errors.
- The project utilizes specialized text abstractions to enforce type safety and domain-specific offset calculations across rule helpers and lint checks.

## Problem Statement

Calculating text lengths and offset ranges using primitive integer operations introduces subtle character boundary bugs and inconsistent range representations across syntax analysis passes.

## Decision

- **R-EDC36F7C-001** SHOULD: Components integrating with range-based abstractions SHOULD coordinate ruff_text_size::TextLen with ruff_text_size::Ranged to ensure consistent start and end boundary arithmetic.

## Policy Block

In scope:

- Syntax analysis rule helpers and inspection checks computing text lengths and token bounds
- Rule diagnostic generation that measures string lengths or character spans

Out of scope:

- General application utility routines unrelated to source code text measurement or range positioning
- External IO interactions that handle raw network streams or binary byte buffers

Exceptions:

- **EXC-20-001** Operating directly on low-level binary encodings where character boundaries and text size semantics do not apply
  Approval: Architecture review group
  Documentation: Document the low-level byte manipulation requirements in the implementation commentary

## Rationale

- Adopting ruff_text_size::TextLen provides a unified, strongly-typed interface for determining text length across strings and AST structures.
- Evidence across multiple rule modules demonstrates consistent reliance on ruff_text_size::TextLen alongside range traits to preserve offset integrity.
- Enforcing trait-based length queries prevents arithmetic mistakes between raw byte counts and token span coordinates.

## Consequences

Positive:

- Eliminates subtle offset slicing errors by standardizing text length calculations on strongly-typed dimensions.
- Ensures interoperability between string inspection helpers and AST range abstractions.
- Improves code maintainability and clarity across lint rule implementations.

Negative:

- Introduces strict trait dependency requirements across all rule inspection modules.
- Requires developers to convert between primitive sizes and domain text dimensions when interfacing with external libraries.

## Alternatives

- Use primitive integer length methods directly on string slices (rejected)
  Rejected because: Fails to provide compile-time type safety against mismatching byte indices and character offsets, leading to potential slicing panics
  When valid: Only in standalone micro-benchmarks or isolated non-AST text utilities
- Encapsulate text length logic inside custom ad-hoc helper functions per rule module (rejected)
  Rejected because: Creates duplicated logic and inconsistent offset semantics across disparate lint rules
  When valid: Prototyping an experimental rule before promoting it into the shared codebase

## Risks

- Incorrect conversion between primitive integer offsets and text size types during refactoring
  Mitigation: Enforce automated test coverage verifying boundary conditions and multi-byte character ranges
  Owner: Linting infrastructure team
- Performance overhead from trait abstraction layers in hot token-scanning loops
  Mitigation: Ensure trait methods inline effectively through compilation checks and benchmark verification
  Owner: Core architecture team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Import the trait within rule helper modules to enable text length computation on string slices and syntax nodes.
- Combine text length outputs with range types to construct diagnostic fix spans and replacement boundaries.

## Continuation Context

Verify commands:

- Discover the project test runner and execute the test suite covering rule analysis modules.
- Discover the project static type checker and linter to verify trait compliance across rule implementations.

Accept when:

- All rule test suites pass with zero regressions in text range positioning.
- Static analysis reports no type errors or unconstrained primitive integer arithmetic on text ranges.

## Enforcement

- Verified by: Automated continuous integration pipeline running test suites and static checks
- Verified by: Peer code review verifying adherence to trait-based text measurement
- Violation handling: Pull requests containing primitive integer length operations on AST tokens are blocked from merging.
- Violation handling: Violations flagged during review must be refactored to use the standardized text size trait.
- Exception process: Submit an architectural variance request detailing why standard text size abstractions cannot be used.
- Exception process: Obtain approval from the core linter architecture maintainers prior to merging.
