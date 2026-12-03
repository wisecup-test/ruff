---
version: 2
name: ffcc9040-a544-4f8a-bb18-08ffc1f000bd-adoption-of-crate-other-interpolated-string-interpolatedstringlayout-for-interpolated-string-formatting-formatters-handling-9f6f9030e408f885
description: "Adoption of crate::other::interpolated_string::InterpolatedStringLayout for Interpolated String Formatting: Formatters Handling Interpolated String Expressions Containing"
metadata:
  actual:
    adr_id: ffcc9040-a544-4f8a-bb18-08ffc1f000bd
    status: accepted
    candidate_group_id: 12f4d9d6-eda8-4129-9062-42df72df31c4
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
      - src/statement/**
---

# Adoption of crate::other::interpolated_string::InterpolatedStringLayout for Interpolated String Formatting: Formatters Handling Interpolated String Expressions Containing

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/expression/**`
- `src/statement/**`

## Context

- Interpolated string expressions require specialized formatting decisions including line breaking, quote handling, and indentation of embedded expressions.
- Both expression formatters and statement formatters must agree on layout dimensions to prevent malformed or contradictory line wraps.
- The codebase establishes crate::other::interpolated_string::InterpolatedStringLayout alongside crate::string::StringLikeExtensions as the shared layout contract across formatting contexts.

## Problem Statement

Formatting interpolated strings consistently across expressions and containing statements is challenging because line breaks within expressions alter the overall statement layout. Without a centralized abstraction, individual formatters implement conflicting wrapping rules, resulting in inconsistent indentation, improper quote handling, and diverging formatting behavior between different interpolated string types.

## Decision

- **R-FFCC9040-001** MUST: Formatters handling interpolated string expressions and containing statements MUST use crate::other::interpolated_string::InterpolatedStringLayout to determine line breaking, wrapping, and layout structuring rather than implementing ad-hoc string formatting logic.

## Policy Block

In scope:

- Formatting logic for interpolated string expressions and template strings
- Statement formatters that position and wrap assignments containing interpolated string expressions

Out of scope:

- Formatting of non-string expressions without embedded syntax expressions
- Simple string literal formatting requiring no layout coordination

Exceptions:

- **EXC-20-001** A string expression does not contain interpolated expressions or custom formatting boundaries
  Approval: Architecture review by module owners
  Documentation: Document the divergence rationale within the module header

## Rationale

- Centralizing layout calculation in crate::other::interpolated_string::InterpolatedStringLayout ensures consistent wrapping semantics across all interpolated string variants.
- Reusing layout decisions across statement and expression formatters prevents conflicting line-breaking choices.
- Using crate::string::StringLikeExtensions standardizes property inspection across string-like abstract syntax tree structures.

## Consequences

Positive:

- Unified formatting behavior and wrapping policies across all interpolated string expressions
- Reduced code duplication across expression and statement formatting logic
- Streamlined addition of future interpolated string syntax variants through established layout contracts

Negative:

- High coupling between expression formatting modules and statement formatting modules
- Increased cognitive overhead when modifying shared layout calculations affecting multiple syntax nodes

## Alternatives

- Autonomous per-expression layout implementations without a shared layout module (rejected)
  Rejected because: Causes layout divergence and code duplication between similar interpolated string expressions and statement formatters
  When valid: Valid when expressions have completely disjoint syntactic and formatting requirements
- Generic literal string formatting for all interpolated strings (rejected)
  Rejected because: Fails to handle multi-line expression expansions, quote normalization, and prefix handling inherent to interpolated strings
  When valid: Valid when strings contain no dynamic expressions or interpolation constructs

## Risks

- Changes to layout heuristics in the shared module may inadvertently alter formatting across multiple distinct string expression types
  Mitigation: Validate all layout modifications against comprehensive formatting test suites covering all string syntax variations
  Owner: Engineering Team
- Tight coupling between statement formatting and expression layout structures increases refactoring overhead
  Mitigation: Encapsulate layout queries behind clean trait boundaries and layout inspection contracts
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
- Formatters for string expressions must delegate structural partitioning and layout selection to the designated layout abstraction rather than implementing custom splitting routines.
- When extending the syntax tree with new interpolated string expressions, verify that layout decisions conform to existing layout enum variants.

## Continuation Context

Verify commands:

- Discover and execute the project test suite covering formatter layout and string formatting logic.
- Discover and run the project compilation verification commands to validate trait adherence and layout type constraints.

Accept when:

- All formatters handling interpolated strings derive their layout decisions from crate::other::interpolated_string::InterpolatedStringLayout
- The project test suite passes with zero formatting regressions across expression and statement formatting test cases
- No duplicated layout partitioning or quote selection logic exists outside the shared layout module

## Enforcement

- Verified by: Automated test suites executing format and verify checks across syntax fixtures
- Verified by: Peer code review confirming adherence to shared layout abstractions
- Violation handling: Pull requests introducing independent layout calculations for interpolated strings will be rejected in code review
- Violation handling: Automated formatting regression test failures will block merging
- Exception process: Submit an architectural proposal detailing why the shared layout contract cannot satisfy the specific syntax requirement
- Exception process: Obtain approval from crate maintainers before introducing alternative formatting mechanisms
