---
version: 2
name: cross-cutting-protocol-definitions-tuple-like-sequence-32c7
description: "Vendored Type Extensions Module Protocol Definitions (ty_extensions): Protocol Definitions Tuple Like Sequence Interfaces"
metadata:
  actual:
    adr_id: 32c7f295-d781-4ffb-91ec-02ba90a071c2
    status: accepted
    candidate_group_id: a2cc01aa-f9fa-4d43-8320-9db3feaf244a
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - ty_extensions/**
---

# Vendored Type Extensions Module Protocol Definitions (ty_extensions): Protocol Definitions Tuple Like Sequence Interfaces

Scope: applies to `crates/ty_vendored/ty_extensions/**`.

These rules are ALWAYS ACTIVE for:
- Structural subtyping protocols and static assertion contracts defined within the internal typing extensions module

### Rules

- **R-32C7F295-001** SHOULD: Protocol definitions for tuple-like and sequence interfaces SHOULD declare field types with generalized tuple types and variadic callable signatures to maintain assignment compatibility with specialized concrete implementations.

### Verify

- Discover the repository test runner from the project manifests and execute the test suite covering type extensions.
- Discover the static analysis and type checking verification scripts from the project configuration and execute them across the type definitions.

**Accept when:**

- All type stub protocol definitions pass static type verification without assignability errors.
- Static assertion contracts and protocol subtyping checks execute cleanly against the target environment.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipelines executing static analysis and type checker checks
- Verified by: Architecture and code review on pull requests modifying internal typing stub definitions
- Violation handling: Pull requests introducing non-compliant protocol signatures or unverified type contracts are blocked from merging until resolved
- Exception process: Propose documented exceptions to the engineering team with static analysis test cases demonstrating technical necessity
</enforcement>
