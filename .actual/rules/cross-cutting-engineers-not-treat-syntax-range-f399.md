---
version: 2
name: cross-cutting-engineers-not-treat-syntax-range-f399
description: "Ranged Start Offset Accessor Pattern for Syntax Location Derivation: Engineers Not Treat Syntax Range Start"
metadata:
  actual:
    adr_id: f3991235-6d7f-4bf3-bed2-fd2ff83aff26
    status: accepted
    candidate_group_id: b32536f5-47c5-43f9-b148-5e93bda64df6
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# Ranged Start Offset Accessor Pattern for Syntax Location Derivation: Engineers Not Treat Syntax Range Start

Scope: applies to `crates/ruff_python_parser/src/**`.

These rules are ALWAYS ACTIVE for:
- Lexical analysis, token processing, and syntax tree parsing components requiring text range position derivations.
- Parser error recovery and diagnostic reporting workflows needing coordinate offsets.

### Rules

- **R-F3991235-001** MUST_NOT: Engineers MUST_NOT treat syntax range start offsets as execution telemetry or distributed tracing spans within parser and lexer components.

### Verify

- Discover and run the project's test suite to ensure all syntax parsing and token offset test suites pass without regression.
- Discover and run the static analysis checks in the repository to confirm compliance with range coordinate handling conventions.

**Accept when:**

- All unit and snapshot test suites for parsing and lexical analysis pass with zero failures.
- Syntax error diagnostics accurately reflect the start boundaries of unexpected tokens.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites verifying parser snapshot accuracy and offset derivations.
- Verified by: Peer code review evaluating syntax recovery logic and ranged coordinate usage.
- Violation handling: Code reviews will reject pull requests that introduce execution tracing overhead into parser loops or bypass ranged offset accessors.
- Exception process: Exceptions for parser diagnostic tracing or profiling require architectural review and approval from the compiler engineering team.
</enforcement>
