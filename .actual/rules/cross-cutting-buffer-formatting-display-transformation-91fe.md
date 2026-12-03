---
version: 2
name: cross-cutting-buffer-formatting-display-transformation-91fe
description: "ruff_annotate_snippets Domain Model Architecture: Buffer Formatting Display Transformations Implement Standard"
metadata:
  actual:
    adr_id: 91fe15ea-09dd-464e-8c3a-1c22a5a1c925
    status: accepted
    candidate_group_id: 79bacfaf-fc3f-4593-8ce9-0619a22fbd99
    evidence:
      source: deep
  scope:
    root: crates/ruff_annotate_snippets
    paths:
      - src/**
---

# ruff_annotate_snippets Domain Model Architecture: Buffer Formatting Display Transformations Implement Standard

Scope: applies to `crates/ruff_annotate_snippets/src/**`.

These rules are ALWAYS ACTIVE for:
- Definition of diagnostic snippet domain models, message structures, and display lists within diagnostic rendering modules.
- Renderer formatting components translating diagnostic representations into terminal or text output.

### Rules

- **R-91FE15EA-001** SHOULD: Buffer formatting and display transformations SHOULD implement standard formatting traits including std::fmt::Display and std::fmt::Write to maintain predictable stream output.

### Verify

- Discover and run the repository test suite targeting the snippet annotation and rendering domain crate.
- Discover and execute the repository static analysis or linting suite to verify compliance of derived traits and styling contracts.

**Accept when:**

- All unit and integration tests across snippet representation and rendering modules pass without regressions.
- Static analysis checks confirm declarative derive attributes are consistently applied to all domain structures without undocumented manual overrides.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated test suites and linter checks.
- Verified by: Peer code review for changes affecting domain models or public rendering contracts.
- Violation handling: Merge rejection for changes introducing manual trait implementations where standard macro derivation suffices.
- Violation handling: Required refactoring during code review to restore separation between domain data structures and terminal rendering logic.
- Exception process: Explicit architecture review and approval documented in the change request when specialized trait implementations or non-standard styling pipelines are demonstrably necessary.
</enforcement>
