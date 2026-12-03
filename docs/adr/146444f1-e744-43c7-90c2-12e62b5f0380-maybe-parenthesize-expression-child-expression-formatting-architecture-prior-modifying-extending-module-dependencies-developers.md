---
version: 2
name: 146444f1-e744-43c7-90c2-12e62b5f0380-maybe-parenthesize-expression-child-expression-formatting-architecture-prior-modifying-extending-module-dependencies-developers
description: "maybe_parenthesize_expression Child Expression Formatting Architecture: Prior Modifying Extending Module Dependencies Developers"
metadata:
  actual:
    adr_id: 146444f1-e744-43c7-90c2-12e62b5f0380
    status: accepted
    candidate_group_id: 45e6f71d-40fd-4355-949c-8f4db473e9a4
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
      - src/other/**
      - src/statement/**
---

# maybe_parenthesize_expression Child Expression Formatting Architecture: Prior Modifying Extending Module Dependencies Developers

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/expression/**`
- `src/other/**`
- `src/statement/**`

## Context

- AST code formatting requires determining whether nested sub-expressions need enclosing parentheses based on syntactic precedence, operator associativity, and multi-line split constraints.
- Formatting implementations across statements, compound clauses, and expressions independently require child expression layout evaluation.
- Emitting parentheses directly within each AST node formatting implementation causes subtle layout divergences and duplicate precedence checking.
- The formatter crate provides the centralized maybe_parenthesize_expression function and Parenthesize options to unify child expression formatting.

## Problem Statement

AST formatting handlers across statements, expressions, and clauses frequently process nested child expressions that require optional or mandatory parentheses depending on syntactic precedence, operator associativity, or multi-line formatting boundaries. Implementing ad-hoc parenthesis formatting directly within individual AST handlers causes inconsistent line splits, duplicated precedence evaluations, and layout divergences.

## Decision

- **R-146444F1-001** MUST: Prior to modifying or extending module dependencies, developers MUST discover the dependency manifest and authoritative resolution artifact to resolve exact component specifications without relying on ungrounded version assumptions.

## Policy Block

In scope:

- All AST node formatting implementations that enclose nested child expressions, including statements, expressions, and compound clauses
- Formatting handlers configuring expression line-breaking and precedence layout policies

Out of scope:

- Terminal leaf AST nodes that do not contain child expressions
- Formatting routines dedicated strictly to lexical tokens outside expression contexts

## Rationale

- Delegating child expression formatting to maybe_parenthesize_expression guarantees uniform precedence evaluation and parenthesis placement across all AST constructs.
- Using the Parenthesize configuration parameter permits parent formatters to declare structural layout intent without managing low-level parenthesis emission.
- Centralizing parenthesization rules prevents code duplication and isolates layout breaking heuristics to a single maintainable module.

## Consequences

Positive:

- Guarantees uniform parenthesis placement and line-split formatting behavior across all statement, expression, and clause handlers.
- Eliminates duplicated operator precedence comparisons and comment-attachment handling across individual AST format rules.
- Isolates expression parenthesization maintenance and layout heuristics to a single tested module.

Negative:

- Indirect token emission requires all AST formatters to conform strictly to the parameterization contracts of the centralized expression helper.
- Investigating formatting layout regressions requires tracing logic through the centralized expression engine rather than inspecting individual node formatters in isolation.

## Alternatives

- Manual parenthesis emission within each separate AST node formatter (rejected)
  Rejected because: Duplicating parenthesis insertion logic across diverse formatters causes inconsistent line-split behavior and diverges operator precedence handling.
  When valid: Only when formatting isolated non-expression grammar tokens that share no structural layout with language expressions.
- Mandatory unconditional parenthesization of all nested sub-expressions (rejected)
  Rejected because: Emitting redundant parentheses degrades formatted code clarity and violates canonical language style norms.
  When valid: Only when targeting minified or intermediate machine-consumed syntax representations where readability is irrelevant.

## Risks

- Heuristic adjustments within maybe_parenthesize_expression can unintentionally induce formatting regressions across multiple node types.
  Mitigation: Maintain comprehensive syntax formatting fixture suites that test line wrapping and precedence across all statement and expression combinations.
  Owner: engineering team
- Novel syntax additions may present parenthesization requirements unsupported by existing Parenthesize variants.
  Mitigation: Expand the Parenthesize option variants and central engine handlers to accommodate emerging grammar requirements.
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
- Ensure AST node format rules pass the required AST child references and Parenthesize policy flags directly to maybe_parenthesize_expression.
- Verify that comment-attachment behaviors, including dangling and leading comments on child expressions, are preserved through the delegation wrapper.

## Continuation Context

Verify commands:

- Discover and run the project test execution tool to validate formatting test suites across language fixture corpora.
- Execute repository static verification checks to confirm formatting rules adhere to centralized expression module delegation.

Accept when:

- All AST statement and expression formatting test suites execute with zero failures across the syntax fixture corpora.
- Verification checks confirm that all child expression formatting within statement and clause handlers routes through the centralized parenthesization API without manual token emission.

## Enforcement

- Verified by: Continuous integration test suites running syntax formatting fixture corpora
- Verified by: Peer code review verifying that AST node formatters invoke centralized expression formatting APIs rather than generating manual parentheses
- Violation handling: Pull requests that implement custom parenthesis emission or bypass centralized child expression formatting will be rejected during review and required to adopt maybe_parenthesize_expression.
- Exception process: Any exception to centralized child expression formatting must be accompanied by technical documentation detailing why standard precedence and layout routines cannot accommodate the syntax construct.
