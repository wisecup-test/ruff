---
version: 2
name: cross-cutting-itertools-declarative-iterator-combinati-45eb
description: "Adoption of itertools::Itertools for Declarative Iterator Combinations: Modules Not Clone Collect Iterator Streams"
metadata:
  actual:
    adr_id: 45eb3ac7-e04c-4a45-9180-4ad8acaefeb4
    status: accepted
    candidate_group_id: b4785fd7-d0e1-4620-99bb-ce12f6ceded3
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of itertools::Itertools for Declarative Iterator Combinations: Modules Not Clone Collect Iterator Streams

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Lint rule implementations analyzing expression trees, token streams, or statement sequences.
- Diagnostic fix generation and source edit consolidation routines.
- Checker modules validating structural code patterns and syntax constructs.

### Rules

- **R-45EB3AC7-001** SHOULD_NOT: Modules SHOULD NOT clone or collect iterator streams into intermediate heap structures when lazy evaluation through Itertools adapters satisfies the traversal requirement.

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
