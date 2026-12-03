---
version: 2
name: cross-cutting-before-writing-code-that-calls-28b6
description: "Adoption of log Facade for Subsystem Diagnostic Instrumentation: Before Writing Code That Calls Logging"
metadata:
  actual:
    adr_id: 28b67bea-d088-4592-a684-0d19d6144b53
    status: accepted
    candidate_group_id: 51a518d2-a1c0-433a-8e62-1c764ea31708
    evidence:
      source: deep
  scope:
    root: crates/ruff_workspace
    paths:
      - src/**
---

# Adoption of log Facade for Subsystem Diagnostic Instrumentation: Before Writing Code That Calls Logging

Scope: applies to `crates/ruff_workspace/src/**`.

These rules are ALWAYS ACTIVE for:
- All workspace configuration parsing, rule selection resolution, and file traversal subsystems within library crates.

### Rules

- **R-28B67BEA-001** MUST: Before writing code that calls the logging library, the consumer MUST inspect the repository lock artifact to determine the exact resolved version of the logging facade dependency and verify API compatibility against official documentation.

### Verify

- Find and invoke the repository test runner script to verify that diagnostic logging does not alter test assertion outcomes.
- Execute the project static linter script to ensure no direct standard output printing statements exist in library modules.

**Accept when:**

- All subsystem test suites pass verification with diagnostic logging enabled without runtime panics or stream corruption.
- Static analysis and lint checks verify that all diagnostic logging invocations route exclusively through the logging facade rather than direct standard output streams.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks in the continuous integration pipeline that fail on unauthorized standard stream writes in library crates.
- Verified by: Peer review of architectural contributions to workspace configuration and file resolution subsystems.
- Violation handling: Merge requests that write diagnostic output to standard output or standard error directly will be blocked by continuous integration checks.
- Violation handling: Violations detected during code review must be refactored to use the facade logging macros prior to approval.
- Exception process: Exceptions for direct stream printing or custom observability hooks require review and sign-off by the workspace architecture team.
- Exception process: Approved exceptions must be documented in subsystem module comments with explicit justification for bypassing the logging facade.
</enforcement>
