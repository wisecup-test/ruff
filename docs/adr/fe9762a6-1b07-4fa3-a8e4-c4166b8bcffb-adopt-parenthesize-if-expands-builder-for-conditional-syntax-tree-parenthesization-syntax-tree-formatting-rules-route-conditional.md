---
version: 2
name: fe9762a6-1b07-4fa3-a8e4-c4166b8bcffb-adopt-parenthesize-if-expands-builder-for-conditional-syntax-tree-parenthesization-syntax-tree-formatting-rules-route-conditional
description: "Adopt parenthesize_if_expands Builder for Conditional Syntax Tree Parenthesization: Syntax Tree Formatting Rules Route Conditional"
metadata:
  actual:
    adr_id: fe9762a6-1b07-4fa3-a8e4-c4166b8bcffb
    status: accepted
    candidate_group_id: 8fa53e71-b50c-494c-855e-c29a15e8fae1
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
      - src/pattern/**
      - src/statement/**
---

# Adopt parenthesize_if_expands Builder for Conditional Syntax Tree Parenthesization: Syntax Tree Formatting Rules Route Conditional

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/expression/**`
- `src/pattern/**`
- `src/statement/**`

## Context

- Code formatting engines must determine when to enclose syntax constructs in parentheses to preserve semantic clarity and avoid syntactic ambiguity when content exceeds single-line limits.
- Multiple formatting rules across expression, statement, and pattern implementations independently require conditional parenthesization driven by whether layout expands across multiple lines.
- Inconsistent parenthesization strategies across syntax nodes produce formatting discrepancies and fragile custom layout calculations.

## Problem Statement

Formatting syntax nodes such as tuples, string literals, patterns, assignments, lambdas, and compound statements requires conditional parenthesization when elements break across lines. Lacking a centralized layout primitive leads to duplicated measurement logic, inconsistent line-breaking behavior, and conflicting parentheses conventions across the formatting engine.

## Decision

- **R-FE9762A6-001** MUST: Syntax tree formatting rules MUST route conditional parenthesization through crate::builders::parenthesize_if_expands whenever an expression, statement, or pattern requires enclosing parentheses upon layout expansion.

## Policy Block

In scope:

- Formatting rules for expressions, statements, and patterns that require optional or expansion-triggered enclosing parentheses.

Out of scope:

- Formatting logic for tokens or syntax nodes with mandatory fixed delimiters where line expansion does not alter parenthesization.

## Rationale

- Centralizing conditional parenthesization in crate::builders::parenthesize_if_expands guarantees uniform expansion-triggered delimiter behavior across expression, statement, and pattern domains.
- Delegating parenthesization decisions to the builder engine decouples syntax traversal from low-level line measurement and indentation accounting.
- Evidence across multiple grammar constructs confirms that standardizing on a shared builder helper reduces formatting bugs and layout divergence.

## Consequences

Positive:

- Ensures consistent parenthesization behavior across expression, statement, and pattern formatting rules.
- Eliminates redundant manual line-width calculation and custom delimiter insertion logic.
- Simplifies maintenance when updating line-breaking or indentation heuristics across the engine.

Negative:

- Requires formatting rule authors to structure syntax node printing around builder primitives.
- Introduces layout intermediate representation overhead by deferring parenthesization decisions to the expansion solver.

## Alternatives

- Manual line-length pre-computation within each formatting rule (rejected)
  Rejected because: Pre-calculating line widths inside individual formatting rules duplicates layout arithmetic and fails when nested constructs expand.
  When valid: Valid only in standalone single-pass printers without dynamic line-breaking engines.
- Unconditionally parenthesizing compound syntax constructs (rejected)
  Rejected because: Produces overly defensive, noisy output that violates target code style standards for single-line statements and expressions.
  When valid: Valid in minimal code formatters prioritizing simplicity over idiomatic compact formatting.

## Risks

- Incorrect nesting of builder wrappers leading to redundant or double parentheses.
  Mitigation: Enforce parenthesization checks such as verifying existing enclosing parentheses before wrapping nodes in parenthesize_if_expands.
  Owner: engineering team
- Performance regressions from deferred expansion solver evaluations across large syntax trees.
  Mitigation: Benchmark formatter execution across extensive test suites to monitor layout evaluation overhead.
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
- Verify whether the target syntax node already possesses explicit or mandatory parentheses prior to wrapping with the builder.
- Coordinate parenthesize_if_expands with trailing comma and comment placement utilities to ensure correct layout after expansion.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution commands from the repository manifest and execute all formatting engine unit tests.
- Locate and run the integration test suite comparing formatted syntax trees against expected snapshot fixtures.
- Execute the repository linter and static verification checks to confirm compliance with formatting module conventions.

Accept when:

- All syntax node formatting tests pass with identical output across single-line and expanded multiline fixtures.
- No formatting rule introduces redundant or missing parentheses during layout expansion.
- Static analysis and verification suites execute with zero failures or regressions.

## Enforcement

- Verified by: Continuous integration test suites verifying formatting output against snapshot suites.
- Verified by: Automated static analysis checks enforcing architectural builder usage patterns.
- Verified by: Peer review for changes introducing new syntax node formatting rules.
- Violation handling: Pull requests containing custom manual parenthesization logic instead of builder primitives are blocked until refactored.
- Violation handling: Snapshot test discrepancies caused by improper parenthesization trigger immediate build failure.
- Exception process: Exceptions require documented architectural review demonstrating why the standard builder cannot accommodate specific grammar delimiter requirements.
