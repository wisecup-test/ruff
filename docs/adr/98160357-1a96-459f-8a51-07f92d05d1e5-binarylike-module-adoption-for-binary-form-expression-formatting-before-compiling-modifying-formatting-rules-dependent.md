---
version: 2
name: 98160357-1a96-459f-8a51-07f92d05d1e5-binarylike-module-adoption-for-binary-form-expression-formatting-before-compiling-modifying-formatting-rules-dependent
description: "BinaryLike Module Adoption for Binary-Form Expression Formatting: Before Compiling Modifying Formatting Rules Dependent"
metadata:
  actual:
    adr_id: 98160357-1a96-459f-8a51-07f92d05d1e5
    status: accepted
    candidate_group_id: e05633a5-ba9e-4a56-af86-9aea868b23b8
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
---

# BinaryLike Module Adoption for Binary-Form Expression Formatting: Before Compiling Modifying Formatting Rules Dependent

Date: 2025-02-17
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/expression/**`

## Context

- Expression formatting across binary operations, chained comparisons, and boolean expressions shares visual structure, line-wrapping heuristics, and grouping rules.
- Multiple expression formatting modules in the abstract syntax tree formatter independently handle left-hand and right-hand operands separated by binary and comparison operators.
- Without a shared behavioral contract, independent expression formatters risk diverging in parenthesization handling, indentation depth, and line-breaking behavior.

## Problem Statement

Formatting Python expressions with binary-like layouts requires intricate management of operator precedence, parenthesization, line breaks, and operand indentation. Implementing these behaviors independently across binary arithmetic, comparisons, and boolean expressions introduces code duplication and inconsistent formatting output.

## Decision

- **R-98160357-001** MUST: Before compiling or modifying formatting rules dependent on abstract syntax tree definitions, consumers MUST locate the dependency lock artifact and verify the exact resolved contract version.

## Policy Block

In scope:

- Expression formatting modules handling binary operations, boolean expressions, and comparison operations.
- Abstract syntax tree nodes with dual-operand or chained-operand visual representations.

Out of scope:

- Unary expressions, literal values, and leaf nodes without binary operand structure.
- Statement-level formatting components that do not represent expressions.

## Rationale

- Evidence across expression formatting modules demonstrates identical reliance on the BinaryLike abstraction for handling binary operations, comparison operations, and boolean operations.
- Centralizing operand parenthesization and indentation logic within the BinaryLike module guarantees consistent formatting layout across all binary-shaped expressions in the language AST.
- Eliminating duplicated layout code reduces maintenance overhead and prevents visual layout discrepancies between syntactically distinct but structurally similar expressions.

## Consequences

Positive:

- Ensures consistent line-breaking and parenthesization semantics across binary, boolean, and comparison expressions.
- Centralizes complex formatting edge cases, such as comments between operators and long expression splits, in a single reusable abstraction.
- Decreases code volume and maintenance complexity in individual expression formatters.

Negative:

- Introduces an indirection layer that individual expression formatters must adapt to rather than directly transforming AST nodes.
- Requires new expression types with non-standard operand layouts to fit the BinaryLike structural contract.

## Alternatives

- Independent custom formatting implementations for each binary-like expression type (rejected)
  Rejected because: Leads to code duplication and layout drift across binary, boolean, and comparison expression formatting.
  When valid: Only valid when individual expression types possess fundamentally incompatible formatting rules.
- Abstract syntax tree normalization into a synthetic binary node before formatting (rejected)
  Rejected because: Mutates or synthesizes nodes, which complicates comment association and source-to-source fidelity.
  When valid: Valid when syntax transformations are executed prior to code emission without preservation of concrete syntax details.

## Risks

- Subtle semantic differences between boolean short-circuit operators and arithmetic operators might be obscured by a unified formatting model.
  Mitigation: Expose hook points in the BinaryLike abstraction allowing formatters to customize operator spacing while sharing layout engines.
  Owner: engineering team
- AST contract updates could alter operand accessor signatures or node representations.
  Mitigation: Enforce strict dependency lock-resolution checks and comprehensive snapshot test suites for all expression formatting modules.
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
- Implement the BinaryLike contract on formatting adapter types to bridge AST node variants with the common layout engine.
- Verify that parenthesization queries and comment attachment mechanisms integrate with BinaryLike without dropping trivia tokens.

## Continuation Context

Verify commands:

- Discover the repository build and test runner script from the project root and execute the test suite for expression formatting modules.
- Execute the repository linter and format validation check to verify conformity with structural conventions.
- Run repository snapshot test suites to ensure layout stability across all formatted expression variants.

Accept when:

- All expression formatting tests covering binary, boolean, and comparison operations pass without error.
- Snapshot test outputs match expected formatted code without regression in line wrapping or operator alignment.
- No duplicate line-wrapping algorithms exist in expression formatters implementing binary-like syntax.

## Enforcement

- Verified by: Continuous integration test suites and snapshot verification workflows.
- Verified by: Architectural peer review of all pull requests altering expression formatting modules.
- Violation handling: Pull requests introducing bespoke binary expression layout logic without using BinaryLike will be blocked.
- Violation handling: Code review comments will require refactoring to conform to the shared BinaryLike abstraction.
- Exception process: Exceptions require architectural review demonstrating that an expression layout cannot be expressed via BinaryLike.
- Exception process: Approved exceptions must be documented in the relevant formatting module with explicit rationale.
