---
version: 2
name: cross-cutting-test-suites-verifying-diagnostic-formatt-32cb
description: "Adoption of insta for Snapshot Testing of Formatted Outputs and Syntax Directives: Test Suites Verifying Diagnostic Formatting Message"
metadata:
  actual:
    adr_id: 32cb5565-0bdc-4bff-b6c2-c7f0a0df8887
    status: accepted
    candidate_group_id: 21c9b07a-5fed-4f9e-a26a-2561e7b2bc8a
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of insta for Snapshot Testing of Formatted Outputs and Syntax Directives: Test Suites Verifying Diagnostic Formatting Message

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Unit and integration test suites validating diagnostic emitters, message formatting, syntax trivia, and lexer directive structures.
- Test scenarios involving multi-line terminal outputs or structured diagnostic outputs with source ranges.

### Rules

- **R-32CB5565-001** MUST: Test suites verifying diagnostic formatting, message emission, and token lexer structures MUST adopt insta as the standard snapshot testing harness.

### Verify

- Discover and execute the repository test runner targeting unit test suites with snapshot assertions enabled.
- Execute the repository snapshot review tool to verify that all snapshots match their expected baseline without outstanding changes.

**Accept when:**

- All snapshot tests execute and evaluate successfully against their registered snapshots during test execution.
- Snapshot changes resulting from structural or formatting updates are explicitly reviewed and checked into version control.
- No unresolved snapshot divergence errors or uncommitted snapshot artifacts remain in the test suite.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites verifying that all snapshot assertions match saved snapshot states.
- Verified by: Peer code reviews verifying that snapshot changes represent intentional modifications rather than regressions.
- Violation handling: Continuous integration builds fail when snapshot mismatches or pending snapshot updates are detected.
- Violation handling: Pull requests containing undocumented snapshot churn or unreviewed updates are blocked from merging.
- Exception process: Exceptions must be submitted via code review pull request with justification explaining why snapshot validation cannot represent the target test scenario.
- Exception process: Approval is required from the quality engineering review team before bypassing snapshot requirements for complex emitter outputs.
</enforcement>
