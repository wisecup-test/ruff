---
version: 2
name: 9d1c1912-5cef-4fe8-a221-e4c1628adaf3-adoption-of-suitekind-for-compound-statement-suite-formatting-formatter-implementations-select-specific-suitekind-variant
description: "Adoption of SuiteKind for Compound Statement Suite Formatting: Formatter Implementations Select Specific Suitekind Variant"
metadata:
  actual:
    adr_id: 9d1c1912-5cef-4fe8-a221-e4c1628adaf3
    status: accepted
    candidate_group_id: c73e0ff0-c8ed-4966-ad3e-1637c7a1e86b
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/module/**
      - src/other/**
      - src/statement/**
---

# Adoption of SuiteKind for Compound Statement Suite Formatting: Formatter Implementations Select Specific Suitekind Variant

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/module/**`
- `src/other/**`
- `src/statement/**`

## Context

- Abstract syntax tree formatting for compound statements requires managing nested statement blocks, indentation levels, leading comments, and inter-statement blank lines.
- Multiple independent statement formatters including function definitions, class definitions, conditionals, loops, exception handlers, and match cases require consistent suite layout behavior.
- Without a shared suite abstraction, individual statement formatting implementations risk diverging in their comment placement, whitespace handling, and empty body rules.

## Problem Statement

Compound statement formatters must render nested statement suites according to strict formatting rules while maintaining consistent comment placement and whitespace preservation. Handcrafting suite layout within each AST statement rule creates code duplication and leads to subtle formatting inconsistencies across compound construct boundaries.

## Decision

- **R-9D1C1912-001** SHOULD: Formatter implementations SHOULD select the specific SuiteKind variant that matches the syntactic enclosing structure to ensure context-appropriate blank-line thresholds and trailing-trivia handling.

## Policy Block

In scope:

- Formatting components that handle compound AST nodes containing statement suites or statement blocks.
- Module and clause formatting implementations that serialize sequences of child statements.

Out of scope:

- Leaf expressions and simple statement formatters that do not enclose statement suites.
- Trivia and comment parsing logic operating outside the AST node formatting stage.

## Rationale

- Evidence across nine AST formatting modules reveals consistent delegation of statement block rendering to SuiteKind, establishing a unified block-layout architecture.
- Centralizing suite formatting prevents divergence in trailing comment placement, empty body handling, and multi-line statement separation across diverse statement types.
- Encapsulating block formatting rules within SuiteKind simplifies statement formatter implementations by isolating statement-specific logic from generic suite layout.

## Consequences

Positive:

- Standardizes indentation, spacing, and trivia handling across all compound statement bodies in the codebase.
- Prevents drift in comment placement and blank-line preservation across disparate statement structures.
- Consolidates block-level formatting rules into a single maintainable abstraction.

Negative:

- Couples statement formatters to the shared suite classification interface and its internal layout dispatch.
- Requires newly added compound statement AST nodes to integrate with the centralized suite dispatch taxonomy.

## Alternatives

- Direct inline suite formatting within individual statement formatting rules (rejected)
  Rejected because: Duplicates indentation and trivia handling logic across multiple modules, causing divergence in comment attachment and blank-line handling.
  When valid: Valid only in minimal isolated formatters without nested statement body requirements.
- Uniform untyped block formatting without context-specific differentiation (rejected)
  Rejected because: Fails to account for syntactic nuances between different compound blocks such as class bodies, function bodies, and branch clauses.
  When valid: Valid only in languages where block formatting semantics are completely invariant across all syntactic positions.

## Risks

- Modifications to centralized SuiteKind layout logic can unintentionally regress formatting semantics across multiple statement types.
  Mitigation: Maintain comprehensive regression test suites covering all compound statement variations and trivia edge cases.
  Owner: engineering team
- Increased complexity when introducing novel compound syntax constructs that require specialized suite handling.
  Mitigation: Document standard suite classification criteria and provide explicit suite formatting entry points.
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
- Verify that each compound statement formatter passes its target child statements into the suite formatting pipeline alongside the appropriate SuiteKind variant.
- Ensure leading and trailing branch comments are routed to the suite formatting routines to avoid orphan comments during node serialization.

## Continuation Context

Verify commands:

- Discover the workspace build and test tool from the project manifest and execute the formatter test suite.
- Discover the repository static analysis and linting configuration to verify adherence to module boundary rules.

Accept when:

- All discovered formatter test suites pass with zero regressions across compound statement formatting test cases.
- No direct ad-hoc suite formatting logic exists outside of the SuiteKind delegation path.

## Enforcement

- Verified by: Automated regression and unit test suites executed during continuous integration workflows.
- Verified by: Peer code review validating that compound statement formatters delegate block formatting through SuiteKind.
- Violation handling: Pull requests introducing direct ad-hoc suite formatting logic are rejected during automated checks or review.
- Violation handling: Violations require refactoring to delegate block serialization to the standard suite abstraction.
- Exception process: Exceptions require documented technical justification demonstrating syntactic incompatibility with existing suite kinds, approved by the architecture maintainers.
