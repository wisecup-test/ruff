---
version: 2
name: 6de78175-9e4b-4625-80cf-acc092a67ea5-standardized-expression-parenthesization-via-crate-expression-parentheses-statement-clause-formatting-implementations-route-sub
description: "Standardized Expression Parenthesization via crate::expression::parentheses: Statement Clause Formatting Implementations Route Sub"
metadata:
  actual:
    adr_id: 6de78175-9e4b-4625-80cf-acc092a67ea5
    status: accepted
    candidate_group_id: 079767be-67ac-4a66-8a93-f74c87ac261a
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/other/**
      - src/statement/**
---

# Standardized Expression Parenthesization via crate::expression::parentheses: Statement Clause Formatting Implementations Route Sub

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/other/**`
- `src/statement/**`

## Context

- Statement and clause formatting implementations must determine whether contained expressions require syntactic or formatting-induced parentheses.
- Decentralized parenthesization logic across diverse statement nodes causes inconsistent parenthesization behavior, code duplication, and formatting regressions.
- The formatting codebase provides a dedicated internal module, crate::expression::parentheses, exposing maybe_parenthesize_expression and the Parenthesize configuration enum to centralize wrapping rules.
- Multiple statement and clause formatters rely on this shared module to evaluate expression precedence, comments, and line break requirements uniformly.

## Problem Statement

Formatting statements and clauses containing nested sub-expressions requires consistent parenthesization logic to respect operator precedence, comments, and formatting line-split requirements. Without a unified parenthesization mechanism, individual statement implementations would duplicate complex precedence tables and comment-handling logic, leading to divergent formatting behaviors and increased maintenance overhead across the formatting codebase.

## Decision

- **R-6DE78175-001** MUST: Statement and clause formatting implementations MUST route all sub-expression formatting through the crate::expression::parentheses module using maybe_parenthesize_expression rather than implementing custom parenthesis emission logic.

## Policy Block

In scope:

- Formatting rules for statement nodes that contain child expressions.
- Clause and handler formatting rules that wrap conditional expressions, match subjects, or exception expressions.
- Internal formatting modules delegating sub-expression layout to the expression formatting pipeline.

Out of scope:

- Formatting rules for literal tokens and trivia where expressions are not present.
- Type annotation formatting where type expression parenthesization rules diverge from value expression rules.
- Direct string or byte serialization routines outside the structured AST formatting pipeline.

Exceptions:

- **EXC-20-001** A language construct strictly mandates syntactic parentheses regardless of expression precedence or line breaks.
  Approval: Formatting Architecture Maintainers
  Documentation: Document in the specific formatting rule implementation why direct parenthesis formatting is required by language syntax.

## Rationale

- Centralizing parenthesization through crate::expression::parentheses ensures that precedence, comment attachment, and line-split rules remain uniform across all statement constructs.
- Adopting maybe_parenthesize_expression prevents code duplication across individual statement formatters and isolates parenthesis layout changes to a single tested module.
- Configuring parenthesization via the Parenthesize enum preserves explicit control over parenthesization semantics while abstracting the underlying formatting mechanics.

## Consequences

Positive:

- Uniform parenthesis formatting behavior across all statements and clause branches.
- Single point of maintenance for expression precedence and comment-preservation logic during formatting.
- Reduced boilerplate and lower risk of syntax distortion in individual statement formatting implementations.

Negative:

- Tight coupling between statement formatting rules and the internal crate::expression::parentheses module API.
- Indirect formatting logic where parenthesization decisions depend on state managed within the expression formatting pipeline.
- Added abstraction overhead requiring contributors to understand the Parenthesize policy variants.

## Alternatives

- Direct manual parenthesis emission within each statement formatter (rejected)
  Rejected because: Leads to fragmented precedence handling, duplicated comment attachment logic, and inconsistent formatting outputs across statement types.
  When valid: Valid only in trivial formatters without dynamic line wrapping or complex operator precedence.
- AST preprocessing pass that mutates AST nodes to insert explicit parenthesized expression nodes (rejected)
  Rejected because: Mutating the AST increases memory allocation, destroys source mapping fidelity, and degrades formatter performance.
  When valid: Valid in compiler intermediate representation lowering where AST mutability is expected.

## Risks

- Changes to crate::expression::parentheses heuristics may cause unintended formatting shifts across unrelated statements.
  Mitigation: Maintain comprehensive snapshot test suites covering statement and expression formatting permutations.
  Owner: Formatting Subsystem Maintainers
- Misconfigured Parenthesize variants could suppress required parentheses or introduce redundant parentheses.
  Mitigation: Enforce review of Parenthesize variant choices and validate against syntax round-trip test suites.
  Owner: Formatting Subsystem Maintainers

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Call maybe_parenthesize_expression on each sub-expression AST reference within the statement formatting rule, passing the appropriate Parenthesize policy.
- Ensure that leading and trailing comments on sub-expressions are forwarded through the parenthesization helper to avoid orphaned comment trivia.

## Continuation Context

Verify commands:

- Discover the repository test runner script from the workspace configuration and execute the test suite targeting statement formatting.
- Execute the repository formatting and lint verification tasks defined in the workspace scripts to confirm stylistic and architectural compliance.

Accept when:

- All statement formatting tests execute and pass without syntax regressions or redundant parentheses.
- Code review confirms all sub-expression parenthesization in statement formatters uses maybe_parenthesize_expression with an appropriate Parenthesize policy variant.

## Enforcement

- Verified by: Automated continuous integration test suites executing syntax round-trip and formatting snapshot validations.
- Verified by: Peer code reviews required for any modifications to AST statement and clause formatting implementations.
- Violation handling: Pull requests containing direct parenthesis emission or bypassing crate::expression::parentheses are blocked until aligned with standard parenthesization utilities.
- Exception process: Exceptions must be submitted via architectural review with documented syntax constraints proving that the shared parenthesization module cannot accommodate the syntax construct.
