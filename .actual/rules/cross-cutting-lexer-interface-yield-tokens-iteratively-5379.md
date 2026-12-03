---
version: 2
name: cross-cutting-lexer-interface-yield-tokens-iteratively-5379
description: "ruff_python_parser Lexical Analysis Module: Lexer Interface Yield Tokens Iteratively Via"
metadata:
  actual:
    adr_id: 5379c7af-2cbe-4c4b-9fc8-1738910fabc8
    status: accepted
    candidate_group_id: 5cf04764-5e28-4871-a4d6-bd2173bec4ba
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# ruff_python_parser Lexical Analysis Module: Lexer Interface Yield Tokens Iteratively Via

Scope: applies to `crates/ruff_python_parser/src/**`.

These rules are ALWAYS ACTIVE for:
- Source code tokenization and lexical analysis pipelines.
- Python source processing supporting standard module and interactive notebook parsing.

### Rules

- **R-5379C7AF-001** MUST: The lexer interface MUST yield tokens iteratively via next_token until an end-of-file condition is encountered, capturing token ranges and syntax flags without out-of-band state mutation.

### Verify

- Discover and run the repository's test runner across parser test suites to execute all lexer unit and snapshot assertions.
- Discover and execute the repository linter and static verification checks to confirm parser module compliance.

**Accept when:**

- All parser unit and snapshot test suites pass without regressions across all supported parsing modes.
- Lexical analysis accurately produces expected token sequences and structured diagnostic errors for all test fixtures.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites executing snapshot and unit tests for parser components.
- Verified by: Automated code review and static analysis checking adherence to parser module contracts.
- Violation handling: Pull requests introducing unhandled lexical errors, broken snapshots, or unparameterized lexer invocations are blocked from merging.
- Exception process: Architectural exceptions must be reviewed and approved by the core parsing maintainers with accompanying test justifications.
</enforcement>
