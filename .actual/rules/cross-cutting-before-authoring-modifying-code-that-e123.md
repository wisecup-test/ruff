---
version: 2
name: cross-cutting-before-authoring-modifying-code-that-e123
description: "anyhow Adoption for Developer Tooling Error Handling: Before Authoring Modifying Code That Uses"
metadata:
  actual:
    adr_id: e123edcb-45b6-422e-bc5b-c48178b35d2f
    status: accepted
    candidate_group_id: 999bdbd0-aefc-4386-bb3a-3f26d6770c85
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# anyhow Adoption for Developer Tooling Error Handling: Before Authoring Modifying Code That Uses

Scope: applies to `crates/ruff_dev/src/**`.

These rules are ALWAYS ACTIVE for:
- Developer CLI tooling commands, source code generators, and diagnostic utility modules.

### Rules

- **R-E123EDCB-001** MUST: Before authoring or modifying code that uses the adopted error handling library, the consumer MUST inspect the repository dependency manifest and resolution lock artifact to verify the exact resolved version.

### Verify

- Discover the repository test runner from project configuration files and execute the test suite for developer tooling modules.
- Discover the repository static analyzer and verify that all tooling entry point signatures conform to the standardized return type.

**Accept when:**

- All unit tests in developer tooling modules pass cleanly without reporting unhandled panics.
- Static analysis and compilation checks confirm that tooling command entry points return anyhow::Result for error propagation.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites and static analysis checks.
- Verified by: Peer code review prior to merging changes in developer tooling modules.
- Violation handling: Pull requests introducing bespoke error types for internal tooling commands will be flagged during code review and blocked in automated pipeline checks.
- Exception process: Exceptions for non-standard error return types require engineering team review through the standard merge request approval workflow.
</enforcement>
