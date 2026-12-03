---
version: 2
name: cross-cutting-violation-rule-domain-modeling-linter-7bbf
description: "Adoption of crate::Violation for Rule Domain Modeling: Linter Rule Diagnostics Model Their Domain"
metadata:
  actual:
    adr_id: 7bbf75ba-b776-481b-983f-46186a2c0981
    status: accepted
    candidate_group_id: e696ae9d-2b57-433b-b909-5426f86a615c
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of crate::Violation for Rule Domain Modeling: Linter Rule Diagnostics Model Their Domain

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of linter rules reporting diagnostic violations within AST or token inspection checkers.
- Definition of violation metadata, diagnostic messages, and automated fix descriptors.

### Rules

- **R-7BBF75BA-001** MUST: All linter rule diagnostics MUST model their domain violation entity as a dedicated structure implementing the crate::Violation trait through derive-based trait derivation.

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
