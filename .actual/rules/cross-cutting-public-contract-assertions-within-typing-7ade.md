---
version: 2
name: cross-cutting-public-contract-assertions-within-typing-7ade
description: "Vendored Type Extensions Module Protocol Definitions (ty_extensions): Public Contract Assertions Within Typing Extensions"
metadata:
  actual:
    adr_id: 7ade22e2-2e7f-4877-a27f-96294791bfa5
    status: accepted
    candidate_group_id: a2cc01aa-f9fa-4d43-8320-9db3feaf244a
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - ty_extensions/**
---

# Vendored Type Extensions Module Protocol Definitions (ty_extensions): Public Contract Assertions Within Typing Extensions

Scope: applies to `crates/ty_vendored/ty_extensions/**`.

These rules are ALWAYS ACTIVE for:
- Structural subtyping protocols and static assertion contracts defined within the internal typing extensions module

### Rules

- **R-7ADE22E2-001** MUST: Public contract assertions within the typing extensions module MUST expose static assert and subtype relationship declarations for compile-time and analysis-time verification.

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
