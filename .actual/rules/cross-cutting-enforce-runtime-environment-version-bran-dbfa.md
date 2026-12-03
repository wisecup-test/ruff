---
version: 2
name: cross-cutting-enforce-runtime-environment-version-bran-dbfa
description: "Adoption of ty_extensions for Structural Protocols and Static Assertion Contracts: Enforce Runtime Environment Version Branch Guards"
metadata:
  actual:
    adr_id: dbfa9359-634d-44bb-8506-71d80bd3ad2b
    status: accepted
    candidate_group_id: 4904c7ee-2a7e-4432-bbb1-6eeff193a1c2
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - ty_extensions/**
---

# Adoption of ty_extensions for Structural Protocols and Static Assertion Contracts: Enforce Runtime Environment Version Branch Guards

Scope: applies to `crates/ty_vendored/ty_extensions/**`.

These rules are ALWAYS ACTIVE for:
- Structural protocol definitions for tuple-like and sequence interfaces.
- Static contract assertions and subtyping implication checks.
- Type interface stubs and typing extension modules.

### Rules

- **R-DBFA9359-001** MUST: MUST enforce runtime environment version branch guards when declaring conditional interface methods that depend on underlying platform runtime capabilities.

### Verify

- Discover the repository test runner from the project configuration and execute static type validation against all protocol definitions.
- Discover the linting script declared in the project repository and run static contract verification to assert subtype implications.

**Accept when:**

- Static type analysis passes without attribute variance or assignability errors when checking protocol implementations.
- All static contract assertion statements evaluate to valid subtyping proofs during type evaluation.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration static type checking and contract validation checks.
- Verified by: Peer code review verification of typing protocol definitions and contract assertions.
- Violation handling: Pull requests introducing failing static assertions or non-compliant protocol definitions are blocked from merging until resolved.
- Exception process: Submit an architectural review request with justification when standard library protocols must supersede custom extension protocols.
</enforcement>
