---
version: 2
name: cross-cutting-write-formatinterpolatedstringelement-in-b9e3
description: "Adoption of ruff_formatter::write and FormatInterpolatedStringElement for Interpolated String Formatting: Before Implementing Updating Components That Depend"
metadata:
  actual:
    adr_id: b9e32fb7-fe8f-4032-88ba-e1795ae8553c
    status: accepted
    candidate_group_id: 1d803a98-c036-4d1b-ad19-21bab424c5d9
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/other/**
---

# Adoption of ruff_formatter::write and FormatInterpolatedStringElement for Interpolated String Formatting: Before Implementing Updating Components That Depend

Scope: applies to `crates/ruff_python_formatter/src/other/**`.

These rules are ALWAYS ACTIVE for:
- Syntax formatting components responsible for rendering interpolated, templated, or formatted string AST structures.

### Rules

- **R-B9E32FB7-001** MUST: Before implementing or updating components that depend on the formatting framework, developers MUST discover the dependency lock artifact in the project repository and resolve the exact locked version of the formatting library.

### Verify

- Discover and run the project formatting test suite through the repository build and test automation framework.
- Discover and execute syntax verification and round-trip parsing test suites to verify that formatted string outputs remain parseable and semantically equivalent.

**Accept when:**

- All unit and snapshot test suites for string formatters pass without divergence in formatting expectations.
- String formatting components invoke FormatInterpolatedStringElement and ruff_formatter::write without bypassing the shared element formatting interface.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites executing formatter validation and snapshot regression checks.
- Verified by: Peer code review confirming proper delegation to shared element formatting abstractions.
- Violation handling: Pull requests introducing divergent or ad-hoc string element formatting logic will be blocked until refactored to use FormatInterpolatedStringElement.
- Exception process: Exceptions must be documented with an architectural justification explaining why the shared element formatter cannot accommodate the syntax variant, subject to engineering lead approval.
</enforcement>
