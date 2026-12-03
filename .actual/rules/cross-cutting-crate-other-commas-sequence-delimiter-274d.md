---
version: 2
name: cross-cutting-crate-other-commas-sequence-delimiter-274d
description: "Internal Module Adoption: crate::other::commas for Sequence Delimiter Formatting: Formatter Definitions Implementing Public Node Formatting"
metadata:
  actual:
    adr_id: 274dc6e0-6194-4a62-a550-e27d436da1e2
    status: accepted
    candidate_group_id: 47efc2d6-dc83-4284-8aed-39ca55c517ae
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/other/**
      - src/statement/**
---

# Internal Module Adoption: crate::other::commas for Sequence Delimiter Formatting: Formatter Definitions Implementing Public Node Formatting

Scope: applies to `crates/ruff_python_formatter/src/other/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Syntax tree formatting routines that handle comma-delimited sequences of expressions or items.
- Public formatting contract implementations generating structured source code output.

### Rules

- **R-274DC6E0-001** SHOULD: Formatter definitions implementing public node formatting contracts SHOULD derive standard formatting traits to maintain structural consistency across the formatting pipeline.

### Verify

- Discover and run the project formatting verification suite.
- Discover and execute test suites targeting syntax tree formatting.

**Accept when:**

- All discovered formatting verification and regression test suites pass without error.
- Delimiter placement in formatted sequences complies with standardized comma formatting rules without manual string literal injection.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing discovered formatting test suites.
- Verified by: Peer code review validating that sequence formatting delegates delimiter placement to crate::other::commas.
- Violation handling: Pull requests containing manual comma string generation or custom delimiter emission logic will be rejected during review.
- Exception process: Exceptions require documented architectural justification approved by maintainers when unique grammar constraints preclude standard comma handling.
</enforcement>
