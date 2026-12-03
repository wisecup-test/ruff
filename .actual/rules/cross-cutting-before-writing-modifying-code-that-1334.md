---
version: 2
name: cross-cutting-before-writing-modifying-code-that-1334
description: "Adoption of ruff_python_parser for Python Source Parsing: Before Writing Modifying Code That Depends"
metadata:
  actual:
    adr_id: 1334d7e4-533b-4cdf-a450-4d3e92485a1f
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

# Adoption of ruff_python_parser for Python Source Parsing: Before Writing Modifying Code That Depends

Scope: applies to `crates/ruff_python_formatter/src/expression/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Subsystems and test harnesses requiring Python source parsing, abstract syntax tree extraction, or token stream inspection.

### Rules

- **R-1334D7E4-001** MUST: Before writing or modifying code that depends on the parsing module, engineers MUST consult the repository dependency manifest and authoritative lock artifact to verify the exact resolved version.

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
