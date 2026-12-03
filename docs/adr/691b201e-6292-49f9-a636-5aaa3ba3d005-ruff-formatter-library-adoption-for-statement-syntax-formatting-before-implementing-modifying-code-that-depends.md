---
version: 2
name: 691b201e-6292-49f9-a636-5aaa3ba3d005-ruff-formatter-library-adoption-for-statement-syntax-formatting-before-implementing-modifying-code-that-depends
description: "ruff_formatter Library Adoption for Statement Syntax Formatting: Before Implementing Modifying Code That Depends"
metadata:
  actual:
    adr_id: 691b201e-6292-49f9-a636-5aaa3ba3d005
    status: accepted
    candidate_group_id: bcd95099-8043-405e-b4bd-654df01761a8
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/statement/**
---

# ruff_formatter Library Adoption for Statement Syntax Formatting: Before Implementing Modifying Code That Depends

Date: 2025-02-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/statement/**`

## Context

- Syntax tree formatting requires deterministic line breaking, indentation, and trivia preservation across varied statement structures.
- Formatting implementations for statements must coordinate trailing punctuation, whitespace normalization, and expression layout consistently.
- Adopting a centralized formatting library decouples AST traversal logic from concrete output rendering.

## Problem Statement

Without a standardized library abstraction for code formatting, statement-level formatting logic suffers from inconsistent indentation, divergent trivia handling, fragile whitespace logic, and ad hoc punctuation serialization.

## Decision

- **R-691B201E-001** MUST: Before implementing or modifying code that depends on the formatter library, the consumer MUST inspect the repository dependency manifest and lock artifact to resolve the exact locked library version and verify its public API.

## Policy Block

In scope:

- Implementation of formatting logic for all syntax tree statement variants.
- Formatting suite components coordinating sequential statement layouts and vertical spacing.

Out of scope:

- Lexical parsing and AST generation stages preceding the formatting pipeline.
- Independent linting or semantic analysis components that do not emit formatted source text.

## Rationale

- Using ruff_formatter provides standard primitives such as write and format that guarantee deterministic output layout.
- Consolidating statement layout logic under unified formatter contracts simplifies handling of trailing semicolons and multiline expansions.
- Evidence across multiple statement implementations confirms consistent use of shared formatting contracts.

## Consequences

Positive:

- Ensures uniform line wrapping, indentation, and trivia handling across all statement variants.
- Centralizes semicolon management and statement-level whitespace logic in shared formatting utilities.
- Provides predictable suite formatting and nesting behavior across compound and simple statements.

Negative:

- Requires dedicated format wrapper structures for every newly supported statement syntax node.
- Introduces coupling to the formatter library abstractions across all statement handling components.
- Demands careful coordination between syntax tree traversal and layout expansion rules.

## Alternatives

- Direct string interpolation and manual stream emission for statement formatting (rejected)
  Rejected because: Violates separation of concerns by coupling syntax node traversal directly with low-level string generation and indentation management.
  When valid: Valid only in single-purpose scripts or minimal tools where dependency overhead outweighs structural formatting consistency.
- Ad hoc custom serialization abstractions per statement variant (rejected)
  Rejected because: Creates divergent formatting behaviors, increases maintenance overhead, and prevents unified whitespace and trivia management across statement suites.
  When valid: Valid when statement subtrees possess entirely distinct layout paradigms incompatible with standard formatting passes.

## Risks

- Breaking changes in formatter library layout abstractions could alter emitted statement structure.
  Mitigation: Establish comprehensive test suites validating formatting behavior against complex multiline statement syntax.
  Owner: engineering team
- Inconsistent handling of trailing semicolons across distinct statement implementations.
  Mitigation: Encapsulate punctuation handling in shared statement helper utilities to prevent formatting drift.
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
- Implement dedicated formatter structs for each statement syntax type implementing the formatting contract.
- Delegate semicolon and trivia emission to designated statement-level helper abstractions rather than hardcoding punctuation.

## Continuation Context

Verify commands:

- Discover the repository test runner from the build manifest and execute test suites targeting statement formatting components.
- Discover and run the project code linter and type checker to verify compliance with formatter contract interfaces.

Accept when:

- All statement formatter components successfully compile against the resolved formatter library interfaces.
- Formatting verification suites pass with zero discrepancies across statement syntax structures.
- Static analysis confirms all statement formatters invoke the centralized write and format methods without manual buffer manipulations.

## Enforcement

- Verified by: Continuous integration automated test suites validating formatter output against expected syntax snapshots.
- Verified by: Static analysis and build checks ensuring conformance to statement formatting contracts.
- Verified by: Peer code review verifying adherence to library formatting contracts for all new statement structures.
- Violation handling: Pull requests introducing direct string concatenation or bypassing formatter write methods are blocked by continuous integration.
- Violation handling: Unformatted or divergent statement outputs trigger automated build failures until aligned with formatter contracts.
- Exception process: Exceptions must be submitted via an architecture review request detailing why standard formatter contracts cannot accommodate the syntax construct.
- Exception process: Temporary allowances require an approved mitigation plan and scheduled alignment with the unified formatter interface.
