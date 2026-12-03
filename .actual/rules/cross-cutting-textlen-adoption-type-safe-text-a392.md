---
version: 2
name: cross-cutting-textlen-adoption-type-safe-text-a392
description: "ruff_text_size::TextLen Adoption for Type-Safe Text Measurement: Rule Implementations Not Calculate Text Lengths"
metadata:
  actual:
    adr_id: a3921dea-2534-4a9b-a2cb-433ec329270c
    status: accepted
    candidate_group_id: 07104e2a-2779-4f05-b888-87a32bdc8391
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# ruff_text_size::TextLen Adoption for Type-Safe Text Measurement: Rule Implementations Not Calculate Text Lengths

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Syntax analysis rule helpers and inspection checks computing text lengths and token bounds
- Rule diagnostic generation that measures string lengths or character spans

### Rules

- **R-A3921DEA-001** MUST_NOT: Rule implementations MUST_NOT calculate text lengths using unconstrained primitive integer types or raw byte indexing when determining ranges for diagnostic reporting.

### Verify

- Discover the project test runner and execute the test suite covering rule analysis modules.
- Discover the project static type checker and linter to verify trait compliance across rule implementations.

**Accept when:**

- All rule test suites pass with zero regressions in text range positioning.
- Static analysis reports no type errors or unconstrained primitive integer arithmetic on text ranges.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline running test suites and static checks
- Verified by: Peer code review verifying adherence to trait-based text measurement
- Violation handling: Pull requests containing primitive integer length operations on AST tokens are blocked from merging.
- Violation handling: Violations flagged during review must be refactored to use the standardized text size trait.
- Exception process: Submit an architectural variance request detailing why standard text size abstractions cannot be used.
- Exception process: Obtain approval from the core linter architecture maintainers prior to merging.
</enforcement>
