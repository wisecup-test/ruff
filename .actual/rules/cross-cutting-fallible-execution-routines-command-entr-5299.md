---
version: 2
name: cross-cutting-fallible-execution-routines-command-entr-5299
description: "anyhow Adoption for Developer Tooling Error Handling: Fallible Execution Routines Command Entry Points"
metadata:
  actual:
    adr_id: 52990350-a95c-4096-831b-1b03348ad733
    status: accepted
    candidate_group_id: 999bdbd0-aefc-4386-bb3a-3f26d6770c85
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# anyhow Adoption for Developer Tooling Error Handling: Fallible Execution Routines Command Entry Points

Scope: applies to `crates/ruff_dev/src/**`.

These rules are ALWAYS ACTIVE for:
- Developer CLI tooling commands, source code generators, and diagnostic utility modules.

### Rules

- **R-52990350-001** MUST: Fallible execution routines and command entry points within developer tooling modules MUST return anyhow::Result as their standard error propagation type.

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
