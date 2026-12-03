---
version: 2
name: cross-cutting-rule-evaluation-functions-derive-diagnos-f4e3
description: "LintContext Internal Module Adoption: Rule Evaluation Functions Derive Diagnostic Violations"
metadata:
  actual:
    adr_id: f4e35346-0947-46a9-8460-cab92b032ef7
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

# LintContext Internal Module Adoption: Rule Evaluation Functions Derive Diagnostic Violations

Scope: applies to `crates/ruff_linter/src/checkers/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Rule evaluation modules responsible for static analysis, syntax checking, and diagnostic emission.
- Handlers processing syntax tree nodes, logical lines, tokens, comments, and file header directives.

### Rules

- **R-F4E35346-001** SHOULD: Rule evaluation functions SHOULD derive diagnostic violations and source text ranges directly from LintContext helper methods rather than maintaining local traversal state.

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
