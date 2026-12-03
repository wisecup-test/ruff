---
version: 2
name: cross-cutting-syntax-driven-formatting-modules-parse-a725
description: "Adoption of ruff_python_parser for Python Source Parsing: Syntax Driven Formatting Modules Parse Python"
metadata:
  actual:
    adr_id: a725661b-aa1c-48b6-a154-76460219e53e
    status: accepted
    candidate_group_id: 92a80c9d-87f1-430f-9fe9-3cf29d6bb8da
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
      - src/statement/**
---

# Adoption of ruff_python_parser for Python Source Parsing: Syntax Driven Formatting Modules Parse Python

Scope: applies to `crates/ruff_python_formatter/src/expression/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Subsystems and test harnesses requiring Python source parsing, abstract syntax tree extraction, or token stream inspection.

### Rules

- **R-A725661B-001** MUST: All syntax-driven formatting modules MUST parse Python source code into abstract syntax trees and token sequences via ruff_python_parser::parse_module.

### Verify

- Discover the project verification runner from the repository manifest and execute the test suite covering syntax parsing and formatting.
- Execute the repository linting and formatting validation routines to confirm compliance with parser conventions.

**Accept when:**

- All unit and integration tests exercising ruff_python_parser::parse_module pass without error.
- Syntax parsing accurately exposes tokens, trivia, and abstract syntax tree structures across all test cases.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test pipelines executing automated parser and formatter test suites.
- Verified by: Peer code review verifying that source parsing uses the approved parser module rather than custom tokenizers.
- Violation handling: Pull requests introducing redundant parsing logic or unauthorized parser dependencies will be blocked until refactored.
- Exception process: Exceptions require formal architectural review and approval from the core engineering team.
</enforcement>
