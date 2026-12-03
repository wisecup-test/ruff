---
version: 2
name: cross-cutting-before-authoring-modifying-protocol-defi-d2a3
description: "ty_extensions Structural Protocol Architecture: Before Authoring Modifying Protocol Definitions That"
metadata:
  actual:
    adr_id: d2a30e9a-a2b0-49cc-b57f-f9c3b0b2b0a8
    status: accepted
    candidate_group_id: 2f3761a7-08c0-4dab-a826-3c42e0041d38
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - ty_extensions/**
---

# ty_extensions Structural Protocol Architecture: Before Authoring Modifying Protocol Definitions That

Scope: applies to `crates/ty_vendored/ty_extensions/**`.

These rules are ALWAYS ACTIVE for:
- Definitions of public protocol stubs and structural contracts in ty_extensions
- Type interface definitions modeling named tuple and iterator interfaces

### Rules

- **R-D2A30E9A-001** MUST: Before authoring or modifying protocol definitions that depend on external libraries, developers MUST discover the dependency manifest and authoritative lock artifact to resolve exact dependency versions.

### Verify

- Discover and execute the repository type-checking test suite to verify structural protocol assignability.
- Discover and run the project static contract verification suite to ensure static assertions pass.

**Accept when:**

- All structural protocol stubs pass static type validation without assignability errors across concrete target classes.
- All static assertions and subtyping checks in the test suite execute without failure.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration pipelines running automated static type analysis on type stub definitions.
- Verified by: Peer review on pull requests modifying public typing interfaces and protocol stubs.
- Violation handling: Pull requests introducing non-assignable protocol signatures or unverified runtime methods are blocked from merging.
- Violation handling: Static type checking failures in CI require correction of attribute variance or callable parameterizations before approval.
- Exception process: Exceptions must be submitted via architectural review issue detailing why structural assignability cannot be achieved under standard protocol rules.
- Exception process: Temporary waivers require sign-off by the type system maintainers and documented tracking issues.
</enforcement>
