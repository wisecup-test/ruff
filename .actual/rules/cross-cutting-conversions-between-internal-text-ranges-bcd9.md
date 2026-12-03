---
version: 2
name: cross-cutting-conversions-between-internal-text-ranges-bcd9
description: "ruff_text_size Ranged Trait for Uniform Source Range Representation: Conversions Between Internal Text Ranges External"
metadata:
  actual:
    adr_id: bcd9cf12-d899-4945-bec7-45d1b0063135
    status: accepted
    candidate_group_id: 68bffc3e-98cf-4e04-b42a-ab25b1008227
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# ruff_text_size Ranged Trait for Uniform Source Range Representation: Conversions Between Internal Text Ranges External

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- Source code span extraction, offset navigation, and cursor positioning across language server and IDE query modules.
- Syntactic element range calculations and docstring structural slice operations.

### Rules

- **R-BCD9CF12-001** MUST: Conversions between internal text ranges and external protocol positions MUST occur exclusively at the outward-facing service boundaries.

### Verify

- Discover the workspace build and test execution command from the repository configuration and run the test suite covering IDE navigation and docstring rendering.
- Execute the repository static analysis and linting command to ensure all source range queries adhere to the standard trait contracts without raw span manipulations.

**Accept when:**

- All automated test suites covering language intelligence, definition lookup, reference searching, and docstring formatting pass cleanly.
- All internal syntactic and docstring constructs exposing source text coordinates adhere to the unified range trait.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks validating type compliance across query interfaces.
- Verified by: Peer code review on all pull requests introducing or modifying source text span extraction.
- Violation handling: Pull requests introducing raw primitive index offsets or redundant range traits will be blocked at continuous integration.
- Violation handling: Code violating range representation standards must be refactored to implement the standard range trait prior to approval.
- Exception process: Submit an architectural exception request detailing the boundary constraints that prevent implementing the unified range trait.
- Exception process: Obtain approval from the core tooling maintainers prior to merging bespoke coordinate representations.
</enforcement>
