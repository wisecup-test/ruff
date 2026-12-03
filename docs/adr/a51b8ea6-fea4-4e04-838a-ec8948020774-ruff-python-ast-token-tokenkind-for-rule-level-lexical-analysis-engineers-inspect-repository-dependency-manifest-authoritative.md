---
version: 2
name: a51b8ea6-fea4-4e04-838a-ec8948020774-ruff-python-ast-token-tokenkind-for-rule-level-lexical-analysis-engineers-inspect-repository-dependency-manifest-authoritative
description: "ruff_python_ast::token::TokenKind for Rule-Level Lexical Analysis: Engineers Inspect Repository Dependency Manifest Authoritative"
metadata:
  actual:
    adr_id: a51b8ea6-fea4-4e04-838a-ec8948020774
    status: accepted
    candidate_group_id: 8f462d90-0a90-457d-9706-36bf40834a35
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# ruff_python_ast::token::TokenKind for Rule-Level Lexical Analysis: Engineers Inspect Repository Dependency Manifest Authoritative

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/rules/**`

## Context

- Multiple rule implementations across diverse lint plugins require direct token inspection to analyze whitespace, trivia, and delimiters.
- Disparate rule checkers require a shared, strongly-typed lexical representation rather than individual token parsing passes or raw string slicing.
- The internal ruff_python_ast module provides ruff_python_ast::token::TokenKind to expose a standardized token enumeration across rule implementations.

## Problem Statement

Rule implementations inspecting source formatting, logical lines, and syntactic trivia require token-level discrimination without duplicating lexical definitions, which would otherwise risk divergent token semantics across rule modules.

## Decision

- **R-A51B8EA6-001** MUST: Engineers MUST inspect the repository dependency manifest and authoritative lock artifact to verify the exact resolved version of internal and external dependencies prior to usage.

## Policy Block

In scope:

- Rule modules and helpers performing lexical, trivia, or logical-line inspection.
- Rule implementations validating whitespace, comments, or token-level syntactic structures.

Out of scope:

- High-level semantic rules operating exclusively on semantic models without lexical requirements.
- Rules relying entirely on abstract syntax tree node attributes without source token inspection.

## Rationale

- Standardizing on ruff_python_ast::token::TokenKind ensures consistent token identification across all rule suites.
- Static enumeration matching provides compile-time exhaustiveness checking, preventing unhandled token variants across rules.
- Evidence across twenty-one rule files confirms that shared token types avoid duplicate lexing logic across distinct rule plugins.

## Consequences

Positive:

- Eliminates duplicate token definitions across independent rule modules.
- Enforces compile-time type safety and exhaustiveness checking during token classification.
- Ensures uniform lexical analysis semantics across logical line and syntactic rules.

Negative:

- Couples rule modules directly to the internal abstract syntax tree and token definitions.
- Requires synchronized updates across rules when upstream grammar updates adjust token variants.

## Alternatives

- Ad-hoc string comparison of raw source slices for token identification (rejected)
  Rejected because: Introduces syntax fragility, bypasses compiler type safety, and duplicates tokenizer logic across rules
  When valid: Never valid within structured rule inspection modules
- Per-rule custom token classifications defined within individual rule modules (rejected)
  Rejected because: Fractures the lexical taxonomy across plugins and incurs high maintenance overhead
  When valid: Only valid when a rule requires isolated custom tokenization outside the standard grammar

## Risks

- Upstream modifications to token variants in ruff_python_ast require coordinated updates across downstream rule match expressions.
  Mitigation: Compiler type checks and exhaustive pattern matching alert developers to unhandled token variants across rules.
  Owner: Engineering Team
- Over-reliance on token scanning in places where higher-level AST node visitors provide clearer abstractions.
  Mitigation: Architectural guidance directs developers to use AST node inspection whenever syntax tree structures provide sufficient context.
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
- Rule implementations should import ruff_python_ast::token::TokenKind directly and leverage exhaustive pattern matching to classify token boundaries.
- When determining token spans, coordinate ruff_python_ast::token::TokenKind evaluations with context locator helpers rather than manually computing character offsets.

## Continuation Context

Verify commands:

- discover_dependency_lock_and_verify_consistency
- discover_and_run_repository_linter_checks
- discover_and_run_repository_test_suite

Accept when:

- All rule implementations compile successfully with exhaustive pattern matching against ruff_python_ast::token::TokenKind.
- Repository verification suites and automated test suites pass without token classification regressions.

## Enforcement

- Verified by: Continuous integration build and type-checking pipelines.
- Verified by: Automated regression test suites validating rule behavior against token fixtures.
- Verified by: Code review processes enforcing standardized token imports.
- Violation handling: Code submissions introducing ad-hoc token definitions or raw string slicing for token analysis will be blocked.
- Exception process: Exceptions require approval from the core architecture maintainers with documented justification for custom tokenization.
