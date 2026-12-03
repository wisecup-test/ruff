---
version: 2
name: cross-cutting-rule-implementations-not-read-raw-ecb7
description: "Adoption of Locator Module for Centralized Source Text Access: Rule Implementations Not Read Raw Source"
metadata:
  actual:
    adr_id: ecb74647-638f-4de9-8bd0-2108dd3b3d99
    status: accepted
    candidate_group_id: 7925cc86-1d61-4677-bb14-4ad291f3f229
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of Locator Module for Centralized Source Text Access: Rule Implementations Not Read Raw Source

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Rule checking implementations evaluating AST nodes, tokens, or comment ranges against source text
- Physical line checkers inspecting source code layout, line lengths, and whitespace
- Automated fix application routines modifying source text slices

### Rules

- **R-ECB74647-001** MUST_NOT: Rule implementations MUST NOT read raw source files directly or maintain independent copies of the source buffer when evaluating syntax ranges or diagnostic spans.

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
