---
version: 2
name: cross-cutting-cursor-adoption-lexical-trivia-token-00b4
description: "ruff_python_trivia::Cursor Adoption for Lexical Trivia and Token Inspection: Before Modifying Introducing Components Utilizing Ruff"
metadata:
  actual:
    adr_id: 00b4fea3-44e6-48a6-87b1-96c1c9cb1863
    status: accepted
    candidate_group_id: 22eed092-43f7-4acc-9945-5f36ec8a7810
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/comments/**
      - src/rules/**
---

# ruff_python_trivia::Cursor Adoption for Lexical Trivia and Token Inspection: Before Modifying Introducing Components Utilizing Ruff

Scope: applies to `crates/ruff_linter/src/comments/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Linter rules and comment analysis modules requiring character-level traversal over source trivia, comments, or non-AST syntactic tokens.
- Helper functions extracting shebangs, docstring delimiters, or inline suppression comments.

### Rules

- **R-00B4FEA3-001** MUST: Before modifying or introducing components utilizing ruff_python_trivia::Cursor, engineers MUST inspect the repository lock artifact to determine the exact resolved dependency version and verify API compatibility.

### Verify

- Discover and execute the project test suite covering unit and snapshot tests for modules utilizing trivia cursor scanning.
- Discover and execute the project static analysis and linting checks to ensure compliance with architectural boundaries and zero-allocation trivia scanning rules.

**Accept when:**

- All unit and snapshot test suites exercising trivia cursor traversal pass without error.
- Static analysis and linter checks verify that character-level scanning in lint rules adheres to ruff_python_trivia::Cursor usage conventions without ad-hoc regular expressions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks running unit and snapshot test suites.
- Verified by: Peer code review verifying adherence to the ruff_python_trivia::Cursor traversal idiom in rule implementations.
- Violation handling: Pull requests introducing ad-hoc regex scanning or manual byte slicing for trivia traversal will be blocked during review.
- Violation handling: Violating modules must be refactored to employ ruff_python_trivia::Cursor before merge.
- Exception process: Submit an architectural review request detailing why ruff_python_trivia::Cursor cannot satisfy the specific tokenization or trivia scanning requirements.
- Exception process: Obtain approval from module maintainers prior to merging any alternative lexical scanning implementation.
</enforcement>
