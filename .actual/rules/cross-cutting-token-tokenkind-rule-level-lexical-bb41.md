---
version: 2
name: cross-cutting-token-tokenkind-rule-level-lexical-bb41
description: "ruff_python_ast::token::TokenKind for Rule-Level Lexical Analysis: Token Evaluations Pair Ruff Python Ast"
metadata:
  actual:
    adr_id: bb41454b-282b-4182-8a69-b7c131cfddf0
    status: accepted
    candidate_group_id: 8f462d90-0a90-457d-9706-36bf40834a35
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# ruff_python_ast::token::TokenKind for Rule-Level Lexical Analysis: Token Evaluations Pair Ruff Python Ast

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Rule modules and helpers performing lexical, trivia, or logical-line inspection.
- Rule implementations validating whitespace, comments, or token-level syntactic structures.

### Rules

- **R-BB41454B-001** SHOULD: Token evaluations SHOULD pair ruff_python_ast::token::TokenKind matching with structured lint contexts or checkers to associate diagnostic ranges with token boundaries.

### Verify

- discover_dependency_lock_and_verify_consistency
- discover_and_run_repository_linter_checks
- discover_and_run_repository_test_suite

**Accept when:**

- All rule implementations compile successfully with exhaustive pattern matching against ruff_python_ast::token::TokenKind.
- Repository verification suites and automated test suites pass without token classification regressions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration build and type-checking pipelines.
- Verified by: Automated regression test suites validating rule behavior against token fixtures.
- Verified by: Code review processes enforcing standardized token imports.
- Violation handling: Code submissions introducing ad-hoc token definitions or raw string slicing for token analysis will be blocked.
- Exception process: Exceptions require approval from the core architecture maintainers with documented justification for custom tokenization.
</enforcement>
