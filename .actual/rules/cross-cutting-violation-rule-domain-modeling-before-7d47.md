---
version: 2
name: cross-cutting-violation-rule-domain-modeling-before-7d47
description: "Adoption of crate::Violation for Rule Domain Modeling: Before Integrating Updating Any Versioned Dependency"
metadata:
  actual:
    adr_id: 7d470fe0-c315-41c5-9834-2872e8c061d5
    status: accepted
    candidate_group_id: e696ae9d-2b57-433b-b909-5426f86a615c
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of crate::Violation for Rule Domain Modeling: Before Integrating Updating Any Versioned Dependency

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of linter rules reporting diagnostic violations within AST or token inspection checkers.
- Definition of violation metadata, diagnostic messages, and automated fix descriptors.

### Rules

- **R-7D470FE0-001** MUST: Before integrating or updating any versioned dependency involved in domain modeling or syntax inspection, the consumer MUST inspect the repository lock artifact to determine the exact resolved version and verify all called APIs against authoritative version documentation.

### Verify

- Discover the project test runner script from the repository manifest and execute tests covering rule diagnostic violations.
- Discover the static analysis and compilation check command to validate that all violation definitions satisfy trait derive requirements without warnings.

**Accept when:**

- All diagnostic rule modules define typed structures implementing crate::Violation with successful compilation and derive macro expansion.
- Automated test suites pass, verifying accurate diagnostic message formatting and source range attribution across all rule violations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration compilation and test runs verifying trait conformance.
- Verified by: Peer review on pull requests introducing or modifying rule violation domain structures.
- Violation handling: Pull requests containing raw string diagnostics or missing crate::Violation implementations are blocked by compilation errors and continuous integration gates.
- Violation handling: Violations flagged during code review must be refactored into typed structs prior to merge.
- Exception process: Exceptions require architectural approval from domain modeling leads and documented rationale demonstrating why a typed violation struct is infeasible.
</enforcement>
