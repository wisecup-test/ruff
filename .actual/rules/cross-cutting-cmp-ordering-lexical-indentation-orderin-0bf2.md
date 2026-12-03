---
version: 2
name: cross-cutting-cmp-ordering-lexical-indentation-orderin-0bf2
description: "Adoption of std::cmp::Ordering for Lexical and Indentation Ordering: Engineering Team Use Std Cmp Ordering"
metadata:
  actual:
    adr_id: 0bf2c390-8241-408f-92f7-9d423869c708
    status: accepted
    candidate_group_id: 485c64ba-cfbf-4321-b680-4d2c955d85f7
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# Adoption of std::cmp::Ordering for Lexical and Indentation Ordering: Engineering Team Use Std Cmp Ordering

Scope: applies to `crates/ruff_python_parser/src/**`.

These rules are ALWAYS ACTIVE for:
- Source code components performing lexical analysis, token stream positioning, or indentation level comparison.
- Interfaces evaluating relative precedence or ordering between syntactic constructs.

### Rules

- **R-0BF2C390-001** MUST: The engineering team MUST use std::cmp::Ordering to represent tri-state comparison results across indentation evaluation and token positioning interfaces.

### Verify

- Discover the workspace test runner from repository configuration and execute the unit test suite verifying indentation and token ordering.
- Run repository linting and static analysis checks to ensure all comparison helpers conform to standard library ordering conventions.

**Accept when:**

- Unit tests for indentation comparison pass across all combinations of tabs, spaces, and boundary column offsets.
- Parser and lexer test suites execute without regression across token range and ordering assertions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test runs executing unit tests and snapshot suites.
- Verified by: Peer code review verifying adherence to std::cmp::Ordering in new parser modules.
- Violation handling: Pull requests introducing ad-hoc comparison enums or raw signed integer comparison methods are rejected during code review.
- Exception process: Submit an architectural review request detailing the performance profiling evidence justifying an alternative comparison strategy.
</enforcement>
