---
version: 2
name: cross-cutting-linter-rules-not-expose-experimental-f0bc
description: "PreviewMode Module for Experimental Rule Feature Gating: Linter Rules Not Expose Experimental Diagnostics"
metadata:
  actual:
    adr_id: f0bcf9b4-fdd2-482d-841a-1eddc7e48bef
    status: accepted
    candidate_group_id: fa12321c-08e7-4751-8279-b814325eb8c5
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# PreviewMode Module for Experimental Rule Feature Gating: Linter Rules Not Expose Experimental Diagnostics

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Rule definitions and configuration settings within the linter engine.
- Test suites asserting diagnostics for rules that have experimental or preview behavior.

### Rules

- **R-F0BCF9B4-001** MUST_NOT: Linter rules MUST_NOT expose experimental diagnostics or syntax transformations to consumers when PreviewMode is set to PreviewMode::Disabled.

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
