---
version: 2
name: cross-cutting-linter-rules-rule-settings-that-2001
description: "PreviewMode Module for Experimental Rule Feature Gating: Linter Rules Rule Settings That Introduce"
metadata:
  actual:
    adr_id: 2001547f-0066-4570-ad10-62436617211b
    status: accepted
    candidate_group_id: fa12321c-08e7-4751-8279-b814325eb8c5
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# PreviewMode Module for Experimental Rule Feature Gating: Linter Rules Rule Settings That Introduce

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Rule definitions and configuration settings within the linter engine.
- Test suites asserting diagnostics for rules that have experimental or preview behavior.

### Rules

- **R-2001547F-001** MUST: Linter rules and rule settings that introduce unstable or experimental semantics MUST gate their activation behind PreviewMode rather than activating unconditionally.

### Verify

- Discover and run the project test runner targeting linter rule test suites.
- Execute the project static analysis and linting verification scripts.

**Accept when:**

- All rule test suites pass with snapshot verifications matching expected diagnostics for both preview states.
- No experimental rule diagnostics trigger under standard configurations where preview mode is disabled.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test execution validating rule diagnostics across preview configurations.
- Verified by: Peer code review verifying that any newly introduced rule behavior is guarded by PreviewMode.
- Violation handling: Pull requests containing ungated experimental diagnostics or missing dual-mode test cases are blocked from merging.
- Exception process: Exceptions for emergency fixes or non-gated utility rules require approval from the linting architecture leads and documented rationale in the pull request.
</enforcement>
