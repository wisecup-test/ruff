---
version: 2
name: cross-cutting-before-integrating-versioned-dependencie-d599
description: "PreviewMode Module for Experimental Rule Feature Gating: Before Integrating Versioned Dependencies Supporting Preview"
metadata:
  actual:
    adr_id: d5997df2-78fd-4619-9f43-77a22f5ff22f
    status: accepted
    candidate_group_id: fa12321c-08e7-4751-8279-b814325eb8c5
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# PreviewMode Module for Experimental Rule Feature Gating: Before Integrating Versioned Dependencies Supporting Preview

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Rule definitions and configuration settings within the linter engine.
- Test suites asserting diagnostics for rules that have experimental or preview behavior.

### Rules

- **R-D5997DF2-001** MUST: Before integrating versioned dependencies supporting preview configuration, engineers MUST inspect the project lock artifact to resolve the exact dependency versions.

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
