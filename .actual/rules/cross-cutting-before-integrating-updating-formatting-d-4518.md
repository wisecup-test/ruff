---
version: 2
name: cross-cutting-before-integrating-updating-formatting-d-4518
description: "ruff_formatter Formatting Engine Adoption: Before Integrating Updating Formatting Dependencies Consumer"
metadata:
  actual:
    adr_id: 4518437a-434b-41d4-9332-fcd79cbde9fc
    status: accepted
    candidate_group_id: 83223966-8760-41fe-b6f5-935e39f50237
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/other/**
      - src/statement/**
---

# ruff_formatter Formatting Engine Adoption: Before Integrating Updating Formatting Dependencies Consumer

Scope: applies to `crates/ruff_python_formatter/src/other/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Syntax formatting implementations processing abstract syntax tree nodes.
- Modules responsible for converting parsed syntax trees into formatted source code.

### Rules

- **R-4518437A-001** MUST: Before integrating or updating formatting dependencies, the consumer MUST inspect the repository lock artifact to resolve the exact locked version.

### Verify

- Discover and run the project test suite using the project build tool.
- Discover and run the project code verification scripts.

**Accept when:**

- All formatting test fixtures pass without discrepancies between actual and expected output.
- Code verification checks pass cleanly across all syntax formatting modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test execution.
- Verified by: Peer code review verifying adherence to ruff_formatter::write usage patterns.
- Violation handling: Pull requests bypassing ruff_formatter::write or performing raw string concatenation must be blocked until refactored.
- Exception process: Exceptions require written technical rationale and approval from module maintainers.
</enforcement>
