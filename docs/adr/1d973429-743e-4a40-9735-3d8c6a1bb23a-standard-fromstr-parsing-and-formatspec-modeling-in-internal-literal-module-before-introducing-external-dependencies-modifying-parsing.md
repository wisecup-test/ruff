---
version: 2
name: 1d973429-743e-4a40-9735-3d8c6a1bb23a-standard-fromstr-parsing-and-formatspec-modeling-in-internal-literal-module-before-introducing-external-dependencies-modifying-parsing
description: "Standard FromStr Parsing and FormatSpec Modeling in Internal Literal Module: Before Introducing External Dependencies Modifying Parsing"
metadata:
  actual:
    adr_id: 1d973429-743e-4a40-9735-3d8c6a1bb23a
    status: accepted
    candidate_group_id: 7e7e8d76-b9db-4d24-9c68-b21025d99401
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_literal
    paths:
      - src/**
---

# Standard FromStr Parsing and FormatSpec Modeling in Internal Literal Module: Before Introducing External Dependencies Modifying Parsing

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_literal`

Applies to:
- `src/**`

## Context

- String parsing requires structured partitioning between fixed literal specifications and dynamic placeholder fields.
- Type definitions enforce explicit static and dynamic representations for parsed format specifiers through dedicated variants.
- Integration with standard string conversion contracts provides idiomatic parsing signatures across the parsing boundary.
- Single-file locality indicates the current implementation serves focused literal parsing requirements without cross-module framework propagation.

## Problem Statement

Parsing format specifications requires distinguishing between statically determinable formatting properties and dynamic runtime placeholders while reporting granular parse errors, yet confining this mechanism to a single module risks divergence from other parsing layers without formalized architectural boundaries.

## Decision

- **R-1D973429-001** MUST: Before introducing external dependencies or modifying parsing contracts that rely on external libraries, developers MUST inspect the repository lock artifact to verify the exact resolved version and adhere to its published API specification.

## Policy Block

In scope:

- Parsing routines handling literal format specifications and placeholder extraction within literal evaluation modules.

Out of scope:

- General lexing and syntax tree construction outside of literal format specification processing.

## Rationale

- Separating static and dynamic format specifications into dedicated domain structures prevents invalid state representations during evaluation.
- Implementing standard conversion traits allows seamless integration with language parsing conventions while maintaining localized error boundaries.
- The pattern is currently isolated to a single module, making lightweight encapsulation appropriate without introducing heavy external parsing frameworks.

## Consequences

Positive:

- Provides deterministic type separation between compile-time format strings and runtime dynamic placeholders.
- Aligns error handling with standard error traits for consistent diagnostic propagation.
- Confines string parsing complexity to a self-contained module boundary.

Negative:

- Restricting patterns to single-file scope limits reuse across broader parsing infrastructure.
- Requires manual synchronization if formatting grammar evolves independently across multiple compiler layers.

## Alternatives

- Adopt an external third-party formatting library for format string grammar evaluation (rejected)
  Rejected because: Introducing external dependencies adds supply-chain overhead and binary bloat for functionality that is cleanly modeled using standard library traits.
  When valid: When format specification requirements demand complex multi-language localization or external specification conformance beyond project requirements.
- Parse format specifications dynamically at runtime without static domain structure separation (rejected)
  Rejected because: Eliminates type-level distinction between static format strings and dynamic expressions, increasing runtime evaluation errors.
  When valid: When format strings are strictly opaque and require no structural validation before rendering.

## Risks

- Format specification grammar inconsistencies between localized parsing and upstream language specifications.
  Mitigation: Maintain comprehensive unit test suites covering edge cases, escape sequences, and recursion limits.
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
- Ensure parsing routines return strongly typed result types conforming to standard error reporting conventions.
- Maintain separation between field name attribute indexing and format specifier character validation.

## Continuation Context

Verify commands:

- Discover the workspace test runner from the repository manifest and execute unit test suites covering the format parsing module.
- Discover and run the project static analysis and linting verification scripts to ensure standard trait conformance.

Accept when:

- All unit tests exercising format string parsing, static specifiers, and dynamic placeholder extractions pass without regression.
- Standard error trait implementations compile and correctly represent all invalid format string syntax conditions.

## Enforcement

- Verified by: Automated continuous integration test suites and code review verification.
- Violation handling: Pull requests introducing unvalidated format string parsing or bypassing standard error traits are blocked until corrected.
- Exception process: Architectural review and consensus documented via an issue tracking ticket prior to merge.
