---
version: 2
name: cross-cutting-modules-defining-high-frequency-lexical-3d75
description: "Adopt static_assertions for Compile-Time Data Structure Size Verification: Modules Defining High Frequency Lexical Syntax"
metadata:
  actual:
    adr_id: 3d75f432-d36b-4c31-83ae-32d8a9514993
    status: accepted
    candidate_group_id: 00f38fc9-9f81-4120-bd1c-a454abc26fc5
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# Adopt static_assertions for Compile-Time Data Structure Size Verification: Modules Defining High Frequency Lexical Syntax

Scope: applies to `crates/ruff_python_parser/src/**`.

These rules are ALWAYS ACTIVE for:
- Definitions of core data structures, syntax tree components, tokens, indentation models, and error descriptors within parser components.

### Rules

- **R-3D75F432-001** SHOULD: Modules defining high-frequency lexical or syntax types SHOULD place static_assertions::assert_eq_size invocations adjacent to the corresponding type definitions or within associated test scopes.

### Verify

- Discover the project build manifest and run the primary compilation command to confirm all static size assertions succeed.
- Discover the project test runner and execute test targets to verify size assertion suites.

**Accept when:**

- Compilation succeeds without static assertion failures across all guarded type declarations.
- Test suites execute successfully with all assertion verification scopes evaluating to valid states.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration compile and check workflows.
- Verified by: Peer code review verification for any changes affecting asserted data structure sizes.
- Violation handling: Compilation failure prevents build completion and blocks pull request merges.
- Violation handling: Changes that modify asserted types without updating or justifying static assertions must be revised before approval.
- Exception process: Submit an architectural review request explaining why a specific type cannot maintain compile-time size invariants, accompanied by benchmark data.
</enforcement>
