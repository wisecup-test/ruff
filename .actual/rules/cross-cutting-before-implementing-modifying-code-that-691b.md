---
version: 2
name: cross-cutting-before-implementing-modifying-code-that-691b
description: "ruff_formatter Library Adoption for Statement Syntax Formatting: Before Implementing Modifying Code That Depends"
metadata:
  actual:
    adr_id: 691b201e-6292-49f9-a636-5aaa3ba3d005
    status: accepted
    candidate_group_id: bcd95099-8043-405e-b4bd-654df01761a8
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/statement/**
---

# ruff_formatter Library Adoption for Statement Syntax Formatting: Before Implementing Modifying Code That Depends

Scope: applies to `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of formatting logic for all syntax tree statement variants.
- Formatting suite components coordinating sequential statement layouts and vertical spacing.

### Rules

- **R-691B201E-001** MUST: Before implementing or modifying code that depends on the formatter library, the consumer MUST inspect the repository dependency manifest and lock artifact to resolve the exact locked library version and verify its public API.

### Verify

- Discover the repository test runner from the build manifest and execute test suites targeting statement formatting components.
- Discover and run the project code linter and type checker to verify compliance with formatter contract interfaces.

**Accept when:**

- All statement formatter components successfully compile against the resolved formatter library interfaces.
- Formatting verification suites pass with zero discrepancies across statement syntax structures.
- Static analysis confirms all statement formatters invoke the centralized write and format methods without manual buffer manipulations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated test suites validating formatter output against expected syntax snapshots.
- Verified by: Static analysis and build checks ensuring conformance to statement formatting contracts.
- Verified by: Peer code review verifying adherence to library formatting contracts for all new statement structures.
- Violation handling: Pull requests introducing direct string concatenation or bypassing formatter write methods are blocked by continuous integration.
- Violation handling: Unformatted or divergent statement outputs trigger automated build failures until aligned with formatter contracts.
- Exception process: Exceptions must be submitted via an architecture review request detailing why standard formatter contracts cannot accommodate the syntax construct.
- Exception process: Temporary allowances require an approved mitigation plan and scheduled alignment with the unified formatter interface.
</enforcement>
