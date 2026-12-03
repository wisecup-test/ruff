---
version: 2
name: cross-cutting-when-integrating-updating-parser-depende-2852
description: "ruff_python_parser Lexical Analysis Module: When Integrating Updating Parser Dependencies Consumers"
metadata:
  actual:
    adr_id: 2852b9c2-16eb-4a68-8941-7fd487e466d3
    status: accepted
    candidate_group_id: 5cf04764-5e28-4871-a4d6-bd2173bec4ba
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# ruff_python_parser Lexical Analysis Module: When Integrating Updating Parser Dependencies Consumers

Scope: applies to `crates/ruff_python_parser/src/**`.

These rules are ALWAYS ACTIVE for:
- Source code tokenization and lexical analysis pipelines.
- Python source processing supporting standard module and interactive notebook parsing.

### Rules

- **R-2852B9C2-001** MUST: When integrating or updating parser dependencies, consumers MUST inspect the project lock file to verify the exact resolved package version before modifying parsing logic.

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
