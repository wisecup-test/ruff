---
version: 2
name: cross-cutting-crate-other-commas-sequence-delimiter-1497
description: "Internal Module Adoption: crate::other::commas for Sequence Delimiter Formatting: Implementations Requiring Conditional Line Break Sensitive"
metadata:
  actual:
    adr_id: 14974a83-dd07-4cfd-a7c0-5cea08bdd4f7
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

# Internal Module Adoption: crate::other::commas for Sequence Delimiter Formatting: Implementations Requiring Conditional Line Break Sensitive

Scope: applies to `crates/ruff_python_formatter/src/other/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Syntax tree formatting routines that handle comma-delimited sequences of expressions or items.
- Public formatting contract implementations generating structured source code output.

### Rules

- **R-14974A83-001** SHOULD: Implementations requiring conditional or line-break-sensitive comma placement SHOULD coordinate delimiter rendering through crate::other::commas abstractions.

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
