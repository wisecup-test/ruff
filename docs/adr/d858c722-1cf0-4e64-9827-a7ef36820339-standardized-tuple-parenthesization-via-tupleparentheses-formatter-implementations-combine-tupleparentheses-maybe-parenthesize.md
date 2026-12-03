---
version: 2
name: d858c722-1cf0-4e64-9827-a7ef36820339-standardized-tuple-parenthesization-via-tupleparentheses-formatter-implementations-combine-tupleparentheses-maybe-parenthesize
description: "Standardized Tuple Parenthesization via TupleParentheses: Formatter Implementations Combine Tupleparentheses Maybe Parenthesize"
metadata:
  actual:
    adr_id: d858c722-1cf0-4e64-9827-a7ef36820339
    status: accepted
    candidate_group_id: ea2cb42e-9630-4a3c-a1e2-4d6e6898a147
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
      - src/other/**
      - src/statement/**
---

# Standardized Tuple Parenthesization via TupleParentheses: Formatter Implementations Combine Tupleparentheses Maybe Parenthesize

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/expression/**`
- `src/other/**`
- `src/statement/**`

## Context

- Formatting syntactical expressions requires nuanced decisions regarding whether surrounding parentheses are mandatory, optional, or prohibited based on surrounding syntactic context.
- Tuple expressions appear across diverse AST construct positions including loop targets, return statements, comprehension clauses, exception handlers, and subscript expressions.
- Decentralized parenthesis formatting logic across AST node formatters leads to divergent formatting output, redundant syntactic checks, and difficult-to-maintain formatting rules.
- The codebase establishes a unified internal module abstraction, TupleParentheses, to encapsulate and govern parenthesis formatting behavior across distinct node formatters.

## Problem Statement

Syntactic constructs containing tuple expressions require distinct parenthesization rules depending on their enclosing grammatical context, such as assignment targets, return values, or subscript indices. In the absence of a unified parenthesization abstraction, individual AST formatters would duplicate parenthesization heuristics, introducing inconsistent formatting behavior and edge-case syntax bugs across formatting rules.

## Decision

- **R-D858C722-001** SHOULD: Formatter implementations SHOULD combine TupleParentheses with maybe_parenthesize_expression and Parenthesize when handling expressions whose parenthesization depends on line layout constraints.

## Policy Block

In scope:

- Formatting rules for statements, expressions, and clauses that enclose child expressions where tuple parenthesis rules apply.
- Implementations of node formatting contracts within the syntax formatter module.

Out of scope:

- Formatting rules for literal tokens and trivia where expression parenthesization semantics do not apply.
- Direct string emission operations that bypass AST expression formatting.

## Rationale

- Static analysis identifies consistent consumption of TupleParentheses across statement formatters, comprehension formatters, exception handler formatters, and expression subscript formatters.
- Centralizing parenthesization options within TupleParentheses ensures that formatting invariants are maintained consistently across all grammar contexts.
- Decoupling node formatting contracts from parenthesization heuristics reduces maintenance overhead and prevents divergence in formatting output.

## Consequences

Positive:

- Guarantees uniform parenthesization behavior for tuple expressions across all statement, expression, and clause formatters.
- Isolates complex parenthesis layout rules within a dedicated module, simplifying individual AST formatting rule implementations.
- Eliminates duplicate syntactic predicates across disparate formatter implementations.

Negative:

- Increases coupling of disparate AST formatters to the shared TupleParentheses module interface.
- Requires new formatting rule implementations to understand and select the correct TupleParentheses variant for their syntactic context.

## Alternatives

- Inline ad-hoc parenthesis checks within each node formatter (rejected)
  Rejected because: Causes logic duplication, inconsistent parenthesis formatting, and increased risk of syntax errors when formatting rules evolve.
  When valid: Only in isolated single-node prototypes where shared formatter infrastructure does not exist.
- Relying strictly on generic expression parenthesization without tuple-specific handling (rejected)
  Rejected because: Generic expression parenthesization fails to capture grammar-specific requirements where single-element or empty tuples have unique parenthesization constraints.
  When valid: In languages or grammars where tuples share identical parenthesization semantics with all other parenthesized expressions.

## Risks

- Incorrect selection of TupleParentheses variants in complex syntactic positions leading to invalid syntax or unwanted formatting churn.
  Mitigation: Cover formatting edge cases with comprehensive AST fixture tests and snapshot verification.
  Owner: engineering team
- Interface changes in TupleParentheses breaking multiple AST formatter implementations across the codebase.
  Mitigation: Treat TupleParentheses as a core internal API with strict module encapsulation and compiler-enforced contract checks.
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
- Formatter rules should import TupleParentheses from the internal tuple expression module and specify the required parenthesization policy when delegating child expression formatting.
- When formatting expressions that require conditional parenthesization, combine TupleParentheses with the expression layout engine to handle multi-line breaking gracefully.

## Continuation Context

Verify commands:

- Discover the project test execution command from repository metadata and run the formatter test suite.
- Discover and run the project static analysis and linting command to verify adherence to module import boundaries.

Accept when:

- All formatter test fixtures and syntax verification suites pass without regression.
- No direct or ad-hoc tuple parenthesis emission logic is introduced outside the designated module abstraction.

## Enforcement

- Verified by: Continuous integration test suite executions verifying formatter output against syntax test cases.
- Verified by: Automated code review checks validating adherence to internal module contracts and architectural boundaries.
- Violation handling: Pull requests introducing ad-hoc tuple parenthesization logic without TupleParentheses will be rejected during review.
- Violation handling: Test failures in formatting snapshot verification will block continuous integration pipelines.
- Exception process: Exceptions must be documented in code review with an explicit rationale detailing why standard tuple parenthesization rules cannot accommodate the specific grammatical position.
