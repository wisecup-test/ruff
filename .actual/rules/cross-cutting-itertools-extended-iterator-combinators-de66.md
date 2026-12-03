---
version: 2
name: cross-cutting-itertools-extended-iterator-combinators-de66
description: "Adoption of itertools::Itertools for Extended Iterator Combinators: Components Performing Multi Step Sequence Transformations"
metadata:
  actual:
    adr_id: de663143-db25-4178-b187-37dd55242004
    status: accepted
    candidate_group_id: e53ca2e0-fa81-45a7-90bc-a95e9250e3ab
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/comments/**
      - src/string/**
---

# Adoption of itertools::Itertools for Extended Iterator Combinators: Components Performing Multi Step Sequence Transformations

Scope: applies to `crates/ruff_python_formatter/src/comments/**`, `crates/ruff_python_formatter/src/string/**`.

These rules are ALWAYS ACTIVE for:
- All formatting pipeline components, comment processors, and token stream transformations requiring sequence combinators.

### Rules

- **R-DE663143-001** MUST: Components performing multi-step sequence transformations MUST import and use the itertools::Itertools trait rather than implementing custom imperative accumulator loops.

### Verify

- Discover and execute the project test runner to validate sequence formatting and comment transformation test suites.
- Execute the project static analysis and linting verification checks across all workspace modules.

**Accept when:**

- All unit and snapshot test suites across formatting and comment processing modules pass without regressions.
- Static analysis checks and compiler passes complete with zero warnings or errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites and static analysis checks executed during continuous integration.
- Verified by: Peer code review validating adherence to declarative iterator combinators over imperative accumulator loops.
- Violation handling: Pull requests introducing duplicate custom iterator helpers or bypassing lock artifact verification are rejected during review.
- Exception process: Exceptions require documented profiling evidence demonstrating iterator abstraction overhead, submitted for architectural review.
</enforcement>
