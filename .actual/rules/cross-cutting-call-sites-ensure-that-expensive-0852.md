---
version: 2
name: cross-cutting-call-sites-ensure-that-expensive-0852
description: "Adoption of the log Facade for Subsystem Logging: Call Sites Ensure That Expensive String"
metadata:
  actual:
    adr_id: 0852c5e0-16fb-486a-8faf-ee3d251db18c
    status: accepted
    candidate_group_id: 2b150f3a-f674-4efe-b2e3-29b5e5b5fe6a
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of the log Facade for Subsystem Logging: Call Sites Ensure That Expensive String

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Internal parser, AST checker, configuration validator, and diagnostic serialization modules.
- Library crates requiring decoupled operational logging and diagnostic traces.

### Rules

- **R-0852C5E0-001** SHOULD: Call sites SHOULD ensure that expensive string formatting within logging calls is lazily evaluated or guarded by logging level checks.

### Verify

- Discover the project test runner and execute the test suite across affected subsystem crates.
- Discover and run the project code verification workflow to validate clean compilation without unused logging imports.

**Accept when:**

- All unit and integration tests pass across the affected subsystem modules.
- Static verification succeeds with zero warnings concerning logging macro invocations or missing dependencies.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated CI validation checks running the project test suite and linter.
- Verified by: Peer review on pull requests touching internal logging call sites.
- Violation handling: Pull requests containing direct standard stream writes in library code are blocked pending migration to the logging facade.
- Violation handling: Unused or malformed log invocations fail static analysis checks in CI.
- Exception process: Submit an exception request documented in code review describing why direct stream writing or alternative logging is required, subject to subsystem maintainer approval.
</enforcement>
