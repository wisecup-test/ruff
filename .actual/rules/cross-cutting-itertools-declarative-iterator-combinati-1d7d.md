---
version: 2
name: cross-cutting-itertools-declarative-iterator-combinati-1d7d
description: "Adoption of itertools::Itertools for Declarative Iterator Combinations: Consumers Inspect Repository Dependency Manifest Resolution"
metadata:
  actual:
    adr_id: 1d7dbfc8-c7af-44fa-a87b-eba839f2ce85
    status: accepted
    candidate_group_id: b4785fd7-d0e1-4620-99bb-ce12f6ceded3
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of itertools::Itertools for Declarative Iterator Combinations: Consumers Inspect Repository Dependency Manifest Resolution

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Lint rule implementations analyzing expression trees, token streams, or statement sequences.
- Diagnostic fix generation and source edit consolidation routines.
- Checker modules validating structural code patterns and syntax constructs.

### Rules

- **R-1D7DBFC8-001** MUST: Consumers MUST inspect the repository dependency manifest and resolution lock artifact to establish the exact locked version of the itertools library and verify API availability against official documentation before implementation.

### Verify

- Discover the project build and test runner from the repository configuration and execute the complete test suite to ensure all rule and checker implementations pass verification.
- Execute the repository static analysis and linting verification pipeline to detect any unidiomatic loops or unused iterator imports.

**Accept when:**

- All unit and integration tests across rules, checkers, and diagnostic fix engines compile and pass without regressions.
- No manual index arithmetic or redundant intermediate collection allocations exist where Itertools combinators provide equivalent declarative functionality.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipelines validating test suites and linting checks.
- Verified by: Peer code review verifying adherence to declarative iterator combinator conventions.
- Violation handling: Pull requests containing manual index loops or unnecessary intermediate allocations for standard combinator patterns must be revised prior to merge approval.
- Exception process: Submit an architecture exception request with accompanying memory and execution benchmark profiles demonstrating why combinator composition is insufficient for the specific hot path.
</enforcement>
