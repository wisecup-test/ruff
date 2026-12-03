---
version: 2
name: cross-cutting-crate-other-commas-sequence-delimiter-7d56
description: "Internal Module Adoption: crate::other::commas for Sequence Delimiter Formatting: Syntax Formatting Contracts Not Construct Manual"
metadata:
  actual:
    adr_id: 7d56e023-dd3f-4d76-8565-6795675e8995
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

# Internal Module Adoption: crate::other::commas for Sequence Delimiter Formatting: Syntax Formatting Contracts Not Construct Manual

Scope: applies to `crates/ruff_python_formatter/src/other/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Syntax tree formatting routines that handle comma-delimited sequences of expressions or items.
- Public formatting contract implementations generating structured source code output.

### Rules

- **R-7D56E023-001** MUST_NOT: Syntax formatting contracts MUST NOT construct manual comma string literals or custom delimiter emission logic when formatting sequence elements.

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
