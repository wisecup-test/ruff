---
version: 2
name: cross-cutting-diagnostic-lint-rule-implementations-acc-9261
description: "LintContext Internal Module Adoption: Diagnostic Lint Rule Implementations Access Parsing"
metadata:
  actual:
    adr_id: 926144de-6ba0-4653-950f-b3a87ce7d8b1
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

# LintContext Internal Module Adoption: Diagnostic Lint Rule Implementations Access Parsing

Scope: applies to `crates/ruff_linter/src/checkers/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Rule evaluation modules responsible for static analysis, syntax checking, and diagnostic emission.
- Handlers processing syntax tree nodes, logical lines, tokens, comments, and file header directives.

### Rules

- **R-926144DE-001** MUST: All diagnostic lint rule implementations MUST access parsing metadata, semantic tokens, and configuration state through the shared LintContext module interface.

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
