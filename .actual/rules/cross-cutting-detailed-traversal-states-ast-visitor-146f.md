---
version: 2
name: cross-cutting-detailed-traversal-states-ast-visitor-146f
description: "Adoption of the log Facade for Subsystem Logging: Detailed Traversal States Ast Visitor Transitions"
metadata:
  actual:
    adr_id: 146f2b2d-9664-4f24-97e0-40267288dc48
    status: accepted
    candidate_group_id: 2b150f3a-f674-4efe-b2e3-29b5e5b5fe6a
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of the log Facade for Subsystem Logging: Detailed Traversal States Ast Visitor Transitions

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Internal parser, AST checker, configuration validator, and diagnostic serialization modules.
- Library crates requiring decoupled operational logging and diagnostic traces.

### Rules

- **R-146F2B2D-001** MUST: Detailed traversal states, AST visitor transitions, and internal debugging signals MUST be emitted using log::debug.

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
