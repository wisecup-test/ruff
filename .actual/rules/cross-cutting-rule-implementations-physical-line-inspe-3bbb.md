---
version: 2
name: cross-cutting-rule-implementations-physical-line-inspe-3bbb
description: "Adoption of Locator Module for Centralized Source Text Access: Rule Implementations Physical Line Inspection Routines"
metadata:
  actual:
    adr_id: 3bbb533d-3f4c-4681-98d7-b74c67cbcdaf
    status: accepted
    candidate_group_id: 7925cc86-1d61-4677-bb14-4ad291f3f229
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of Locator Module for Centralized Source Text Access: Rule Implementations Physical Line Inspection Routines

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Rule checking implementations evaluating AST nodes, tokens, or comment ranges against source text
- Physical line checkers inspecting source code layout, line lengths, and whitespace
- Automated fix application routines modifying source text slices

### Rules

- **R-3BBB533D-001** MUST: All rule implementations, physical line inspection routines, and diagnostic fix transformations MUST access underlying source text and character offset spans exclusively through the shared Locator abstraction.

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
