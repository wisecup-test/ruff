---
version: 2
name: cross-cutting-lexical-diagnostics-syntax-anomalies-col-dd4c
description: "ruff_python_parser Lexical Analysis Module: Lexical Diagnostics Syntax Anomalies Collected Structured"
metadata:
  actual:
    adr_id: dd4c224f-faa0-47ef-a0c2-d8e8e21e1421
    status: accepted
    candidate_group_id: 5cf04764-5e28-4871-a4d6-bd2173bec4ba
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# ruff_python_parser Lexical Analysis Module: Lexical Diagnostics Syntax Anomalies Collected Structured

Scope: applies to `crates/ruff_python_parser/src/**`.

These rules are ALWAYS ACTIVE for:
- Source code tokenization and lexical analysis pipelines.
- Python source processing supporting standard module and interactive notebook parsing.

### Rules

- **R-DD4C224F-001** MUST: Lexical diagnostics and syntax anomalies MUST be collected into structured LexicalError collections returned by finish rather than terminating token generation prematurely.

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
