---
version: 2
name: e730651f-9fd3-42a1-b4bb-574caa49c875-adoption-of-ruff-python-ast-expr-for-ast-expression-inspection-rule-implementations-not-construct-independent-hoc
description: "Adoption of ruff_python_ast::Expr for AST Expression Inspection: Rule Implementations Not Construct Independent Hoc"
metadata:
  actual:
    adr_id: e730651f-9fd3-42a1-b4bb-574caa49c875
    status: accepted
    candidate_group_id: c2332a8a-d9fc-48da-afea-3dd8501dcc47
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/ast/analyze/**
      - src/rules/**
---

# Adoption of ruff_python_ast::Expr for AST Expression Inspection: Rule Implementations Not Construct Independent Hoc

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/checkers/ast/analyze/**`
- `src/rules/**`

## Context

- Lint rules across multiple rule sets require precise inspection of expression syntax nodes and semantic module state.
- A unified expression model prevents redundant AST transformations and guarantees consistent diagnostic span derivation.
- Static analysis rule modules coordinate with checker context to emit diagnostic violations.

## Problem Statement

Inconsistent expression parsing or custom node representations across distinct linter rules lead to diverging diagnostic behavior, fragmented range tracking, and duplicated AST traversal logic.

## Decision

- **R-E730651F-001** MUST_NOT: Rule implementations MUST NOT construct independent, ad-hoc expression syntax trees from raw source text when ruff_python_ast::Expr nodes are available in the checker traversal context.

## Policy Block

In scope:

- All lint rule implementations performing syntactic or semantic inspection on expression nodes.
- AST checker passes that traverse and evaluate expression trees.

Out of scope:

- Lexical and comment-only lint rules that operate strictly on token streams without AST construction.
- Configuration and CLI argument parsing routines that do not process source code ASTs.

## Rationale

- Evidence across 24 files establishes ruff_python_ast::Expr as the canonical expression structure paired with crate::checkers::ast::Checker for violation generation.
- Using ruff_text_size::Ranged on ruff_python_ast::Expr ensures standardized source range calculation without re-parsing source text.
- Centralizing AST expression definitions provides strong compile-time guarantees across disparate lint check suites.

## Consequences

Positive:

- Enforces compile-time type safety across all expression-level lint rules and AST inspection passes.
- Standardizes range extraction and violation reporting through unified traits and semantic context helpers.
- Eliminates redundant AST conversion and parsing overhead across independent lint rules.

Negative:

- Tight coupling of lint rules to the internal representation of ruff_python_ast::Expr requiring coordinated updates upon AST structural shifts.
- Increased memory footprint during recursive AST analysis passes when handling heavily nested expressions.

## Alternatives

- Direct untyped string slicing and regex matching on source text (rejected)
  Rejected because: Eliminates semantic guarantees, fails on syntactically complex nested expressions, and increases maintenance burden.
  When valid: Valid only for lexical token pre-scanning prior to AST construction.
- Generic dynamic abstract syntax tree traversal passing untyped node references (rejected)
  Rejected because: Incurs dynamic dispatch overhead and prevents static compile-time checking of expression variant coverage.
  When valid: Valid in multi-language universal lint engines where statically typed language-specific AST structures are unavailable.

## Risks

- Breaking changes to the ruff_python_ast::Expr enum variants propagate across all consuming rule implementations.
  Mitigation: Maintain strict backward-compatible AST visitor interfaces and provide deprecation windows when modifying node structures.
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
- Rule functions should accept immutable references to ruff_python_ast::Expr and delegate diagnostic emission to crate::checkers::ast::Checker.
- Source span calculations should consistently utilize ruff_text_size::Ranged to obtain accurate diagnostic ranges.

## Continuation Context

Verify commands:

- Discover and run the project static analysis and test validation suites to confirm all expression-inspecting rules compile and pass diagnostic tests.
- Discover and execute the linter verification suite across all rule packages to ensure expression diagnostic fidelity.

Accept when:

- All rule diagnostic functions consume ruff_python_ast::Expr nodes and emit crate::Violation instances through crate::checkers::ast::Checker context.
- Expression range retrieval uniformly relies on the ruff_text_size::Ranged abstraction.
- Verification suites pass without missing diagnostic assertions or type regressions across expression inspection passes.

## Enforcement

- Verified by: Automated static analysis and compilation checks in continuous integration pipelines.
- Verified by: Peer code review of newly authored or modified lint rule implementations.
- Violation handling: Pull requests introducing uncoordinated AST node parsing or bypassing Checker context will be blocked by continuous integration.
- Violation handling: Violations detected during code review must be refactored to consume standard ruff_python_ast::Expr nodes.
- Exception process: Exceptions must be submitted via architectural review with documented justification demonstrating why expression AST nodes cannot represent the target syntax.
- Exception process: Temporary exemptions require sign-off by the core linter architecture maintainers.
