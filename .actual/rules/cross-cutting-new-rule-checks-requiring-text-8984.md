---
version: 2
name: cross-cutting-new-rule-checks-requiring-text-8984
description: "Adoption of Locator Module for Centralized Source Text Access: New Rule Checks Requiring Text Slicing"
metadata:
  actual:
    adr_id: 89841b7d-48c4-46ac-84af-30815bf58b53
    status: accepted
    candidate_group_id: 7925cc86-1d61-4677-bb14-4ad291f3f229
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of Locator Module for Centralized Source Text Access: New Rule Checks Requiring Text Slicing

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Rule checking implementations evaluating AST nodes, tokens, or comment ranges against source text
- Physical line checkers inspecting source code layout, line lengths, and whitespace
- Automated fix application routines modifying source text slices

### Rules

- **R-89841B7D-001** SHOULD: New rule checks requiring text slicing, comment inspection, or range boundary validation SHOULD coordinate their offset calculations directly through the Locator coordinate helpers.

### Verify

- Discover the project test runner invocation from the repository configuration and execute the unit test suite covering rule diagnostics and fix generation.
- Execute the repository static analysis and compilation check to verify that all consuming modules adhere to the Locator API contract.

**Accept when:**

- All unit and integration tests covering rule diagnostic reporting and automated fix application pass without assertion failures.
- Static verification confirms that all rule modules retrieve source slices and coordinate ranges via the Locator interface without raw buffer duplication.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites validating diagnostic ranges and fix application across all test cases.
- Verified by: Peer code review ensuring new rules consume the shared Locator rather than implementing custom source indexing.
- Violation handling: Pull requests introducing direct source reading, independent buffer allocation, or bypassing Locator range mapping are rejected during review.
- Violation handling: Automated continuous integration failure on compilation or test regression.
- Exception process: Exceptions must be proposed via an architectural review issue demonstrating why raw access is required, accompanied by benchmarking and security analysis.
</enforcement>
