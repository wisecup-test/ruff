---
version: 2
name: cross-cutting-before-implementing-updating-rule-logic-8d0f
description: "LintContext Internal Module Adoption: Before Implementing Updating Rule Logic That"
metadata:
  actual:
    adr_id: 8d0fe08a-6530-413d-a4c2-38562159f5d1
    status: accepted
    candidate_group_id: 9a31d908-8330-4447-8417-ccf40f3ff168
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/**
      - src/rules/**
---

# LintContext Internal Module Adoption: Before Implementing Updating Rule Logic That

Scope: applies to `crates/ruff_linter/src/checkers/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Rule evaluation modules responsible for static analysis, syntax checking, and diagnostic emission.
- Handlers processing syntax tree nodes, logical lines, tokens, comments, and file header directives.

### Rules

- **R-8D0FE08A-001** MUST: Before implementing or updating rule logic that relies on workspace or ecosystem dependencies, developers MUST discover the authoritative repository lock file and verify resolved dependency versions against declared ranges.

### Verify

- Discover and execute the repository test suite for all diagnostic rule modules to ensure rules evaluate correctly against target fixtures.
- Run the project static analysis and linting verification scripts to validate adherence to context parameter conventions across all rule implementations.

**Accept when:**

- All diagnostic rule test cases pass without regressions in violation detection or fix generation.
- Rule signatures consistently accept LintContext without introducing redundant ambient parameter passing.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated test suites
- Verified by: Automated structural and linter policy checks in pipeline workflows
- Verified by: Peer code review for all new and modified rule implementations
- Violation handling: Pull requests containing rule implementations that bypass LintContext will fail automated review checks and require refactoring before merge approval.
- Exception process: Exceptions for specialized diagnostic routines requiring isolated execution environments require review approval from the architecture leads and documented rationale.
</enforcement>
