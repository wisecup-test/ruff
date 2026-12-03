---
version: 2
name: cross-cutting-write-formatinterpolatedstringelement-in-d319
description: "Adoption of ruff_formatter::write and FormatInterpolatedStringElement for Interpolated String Formatting: Formatters Not Bypass Formatinterpolatedstringelement Custom Element"
metadata:
  actual:
    adr_id: d319b85d-522b-495d-b86b-3651dd2e6901
    status: accepted
    candidate_group_id: 1d803a98-c036-4d1b-ad19-21bab424c5d9
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/other/**
---

# Adoption of ruff_formatter::write and FormatInterpolatedStringElement for Interpolated String Formatting: Formatters Not Bypass Formatinterpolatedstringelement Custom Element

Scope: applies to `crates/ruff_python_formatter/src/other/**`.

These rules are ALWAYS ACTIVE for:
- Syntax formatting components responsible for rendering interpolated, templated, or formatted string AST structures.

### Rules

- **R-D319B85D-001** MUST_NOT: Formatters MUST_NOT bypass FormatInterpolatedStringElement with custom element serialization logic unless explicitly defined as a distinct string category.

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
