---
version: 2
name: cross-cutting-tests-asserting-concise-directive-lexing-64c9
description: "Adoption of insta for Snapshot Testing of Formatted Outputs and Syntax Directives: Tests Asserting Concise Directive Lexing Localized"
metadata:
  actual:
    adr_id: 64c96e94-1026-456c-be80-7b1bc22cc054
    status: accepted
    candidate_group_id: 21c9b07a-5fed-4f9e-a26a-2561e7b2bc8a
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of insta for Snapshot Testing of Formatted Outputs and Syntax Directives: Tests Asserting Concise Directive Lexing Localized

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Unit and integration test suites validating diagnostic emitters, message formatting, syntax trivia, and lexer directive structures.
- Test scenarios involving multi-line terminal outputs or structured diagnostic outputs with source ranges.

### Rules

- **R-64C96E94-001** SHOULD: Tests asserting concise directive lexing or localized code extractions SHOULD use inline snapshots to maintain test context within the source file.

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
