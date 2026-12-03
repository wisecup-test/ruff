---
version: 2
name: cross-cutting-public-query-interfaces-operating-source-0b2a
description: "ruff_text_size Ranged Trait for Uniform Source Range Representation: Public Query Interfaces Operating Source Code"
metadata:
  actual:
    adr_id: 0b2aa0cb-a95a-4763-be5c-69e671f37325
    status: accepted
    candidate_group_id: 68bffc3e-98cf-4e04-b42a-ab25b1008227
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# ruff_text_size Ranged Trait for Uniform Source Range Representation: Public Query Interfaces Operating Source Code

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- Source code span extraction, offset navigation, and cursor positioning across language server and IDE query modules.
- Syntactic element range calculations and docstring structural slice operations.

### Rules

- **R-0B2AA0CB-001** SHOULD: Public query interfaces operating on source code intervals SHOULD accept and return types implementing the standard range trait rather than scalar offsets.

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
