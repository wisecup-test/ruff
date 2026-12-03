---
version: 2
name: cross-cutting-developers-not-introduce-runtime-size-166d
description: "Adopt static_assertions for Compile-Time Data Structure Size Verification: Developers Not Introduce Runtime Size Checks"
metadata:
  actual:
    adr_id: 166d751c-2dd5-44ca-ab94-ddf1956c7aae
    status: accepted
    candidate_group_id: 00f38fc9-9f81-4120-bd1c-a454abc26fc5
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# Adopt static_assertions for Compile-Time Data Structure Size Verification: Developers Not Introduce Runtime Size Checks

Scope: applies to `crates/ruff_python_parser/src/**`.

These rules are ALWAYS ACTIVE for:
- Definitions of core data structures, syntax tree components, tokens, indentation models, and error descriptors within parser components.

### Rules

- **R-166D751C-001** MUST_NOT: Developers MUST NOT introduce runtime size checks where static_assertions::assert_eq_size can validate structural size invariants at compile time.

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
