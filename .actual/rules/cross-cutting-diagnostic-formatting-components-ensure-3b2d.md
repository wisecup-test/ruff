---
version: 2
name: cross-cutting-diagnostic-formatting-components-ensure-3b2d
description: "Adoption of Colored Colorize Trait for Terminal Output Formatting: Diagnostic Formatting Components Ensure Styled Text"
metadata:
  actual:
    adr_id: 3b2d3aeb-94e3-44f5-b004-76e27efb6f3f
    status: accepted
    candidate_group_id: 24556dcf-79bf-4bea-b13e-a5601d478a9f
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of Colored Colorize Trait for Terminal Output Formatting: Diagnostic Formatting Components Ensure Styled Text

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Formatting and emitting diagnostic messages, syntax errors, and configuration warnings intended for terminal display.
- Terminal logging and console reporting subsystems within the linter codebase.

### Rules

- **R-3B2D3AEB-001** SHOULD: Diagnostic formatting components SHOULD ensure styled text output respects terminal capability detection and non-interactive output mode configurations.

### Verify

- # Discover and execute project test suite from repository configuration to verify diagnostic formatting discovery_runner test --all
- # Discover and run repository static analysis checks to verify consistent styling trait usage discovery_runner lint

**Accept when:**

- Automated test suites pass without color formatting regressions in diagnostic output.
- All diagnostic message formatting modules import and utilize the Colorize trait without raw ANSI sequence escapes.
- Snapshot test suites verify that styled diagnostic output matches expected terminal representations across test fixtures.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites and snapshot verification in continuous integration pipelines.
- Verified by: Static analysis checks and peer code review of diagnostic message emitters and logging modules.
- Violation handling: Pull requests introducing raw ANSI escape sequences or unapproved terminal formatting mechanisms will be blocked until refactored to use the standard extension trait.
- Exception process: Requests to use alternative styling mechanisms or raw terminal controls must be submitted via architecture review with justification demonstrating why the standard extension trait is insufficient.
</enforcement>
