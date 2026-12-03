---
version: 2
name: cross-cutting-formatter-formatter-formatting-component-3015
description: "Source Range Tracing via crate::formatter::Formatter: Formatting Components Use Crate Formatter Source"
metadata:
  actual:
    adr_id: 30151aaf-3cea-439a-8b4f-128f4a0a5bcd
    status: accepted
    candidate_group_id: 6e453877-dfc0-4b23-b4ac-8f12f6061463
    evidence:
      source: deep
  scope:
    root: crates/ruff_formatter
    paths:
      - src/**
---

# Source Range Tracing via crate::formatter::Formatter: Formatting Components Use Crate Formatter Source

Scope: applies to `crates/ruff_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Formatting subsystems handling source span tracking and token layout.
- Internal pipeline stages using crate::formatter::Formatter and source range accessors.

### Rules

- **R-30151AAF-001** MUST: Formatting components MUST use crate::formatter::Formatter with source_range.start() and range.start() to record and track source range offsets within the formatting pipeline.

### Verify

- Discover the project test runner and execute the test suite for the formatter module.
- Discover the repository verification script to validate syntax and boundary checks on range offset usage.

**Accept when:**

- All formatter tests pass cleanly when validating source range offset calculations.
- Source range start queries consistently track node offsets without runtime panics or regression failures.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites.
- Verified by: Peer code review of formatter changes.
- Violation handling: Pull request checks fail when tests fail.
- Violation handling: Code review rejection for unauthorized exposure or manual offset indexing.
- Exception process: Submit an architectural review request detailing why alternative positional representations are necessary.
- Exception process: Obtain explicit sign-off from project maintainers before introducing alternative range abstractions.
</enforcement>
