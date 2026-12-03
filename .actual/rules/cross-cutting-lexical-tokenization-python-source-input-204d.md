---
version: 2
name: cross-cutting-lexical-tokenization-python-source-input-204d
description: "ruff_python_parser Lexical Analysis Module: Lexical Tokenization Python Source Inputs Routed"
metadata:
  actual:
    adr_id: 204d65c6-9773-4f6b-8abb-6167f8ebb1f0
    status: accepted
    candidate_group_id: 5cf04764-5e28-4871-a4d6-bd2173bec4ba
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# ruff_python_parser Lexical Analysis Module: Lexical Tokenization Python Source Inputs Routed

Scope: applies to `crates/ruff_python_parser/src/**`.

These rules are ALWAYS ACTIVE for:
- Source code tokenization and lexical analysis pipelines.
- Python source processing supporting standard module and interactive notebook parsing.

### Rules

- **R-204D65C6-001** MUST: All lexical tokenization of Python source inputs MUST be routed through the ruff_python_parser lexer interface initialized with an explicit parsing Mode and text offset.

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
