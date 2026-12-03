---
version: 2
name: cross-cutting-other-interpolated-string-interpolatedst-8571
description: "Adoption of crate::other::interpolated_string::InterpolatedStringLayout for Interpolated String Formatting: Formatters Handling Interpolated String Expressions Containing"
metadata:
  actual:
    adr_id: 8571cb2a-6e5d-4e59-acdc-0c3cf0efed24
    status: accepted
    candidate_group_id: 12f4d9d6-eda8-4129-9062-42df72df31c4
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
      - src/statement/**
---

# Adoption of crate::other::interpolated_string::InterpolatedStringLayout for Interpolated String Formatting: Formatters Handling Interpolated String Expressions Containing

Scope: applies to `crates/ruff_python_formatter/src/expression/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Formatting logic for interpolated string expressions and template strings
- Statement formatters that position and wrap assignments containing interpolated string expressions

### Rules

- **R-8571CB2A-001** MUST: Formatters handling interpolated string expressions and containing statements MUST use crate::other::interpolated_string::InterpolatedStringLayout to determine line breaking, wrapping, and layout structuring rather than implementing ad-hoc string formatting logic.

### Verify

- Discover and execute the project test suite covering formatter layout and string formatting logic.
- Discover and run the project compilation verification commands to validate trait adherence and layout type constraints.

**Accept when:**

- All formatters handling interpolated strings derive their layout decisions from crate::other::interpolated_string::InterpolatedStringLayout
- The project test suite passes with zero formatting regressions across expression and statement formatting test cases
- No duplicated layout partitioning or quote selection logic exists outside the shared layout module

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites executing format and verify checks across syntax fixtures
- Verified by: Peer code review confirming adherence to shared layout abstractions
- Violation handling: Pull requests introducing independent layout calculations for interpolated strings will be rejected in code review
- Violation handling: Automated formatting regression test failures will block merging
- Exception process: Submit an architectural proposal detailing why the shared layout contract cannot satisfy the specific syntax requirement
- Exception process: Obtain approval from crate maintainers before introducing alternative formatting mechanisms
</enforcement>
