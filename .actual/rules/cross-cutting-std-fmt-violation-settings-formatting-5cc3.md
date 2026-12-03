---
version: 2
name: cross-cutting-std-fmt-violation-settings-formatting-5cc3
description: "Standard Library Module Adoption: std::fmt for Violation and Settings Formatting: Formatting Implementations Not Panic Execute Fallible"
metadata:
  actual:
    adr_id: 5cc3bb73-cae9-4b72-b73b-7ab1de7a31c9
    status: accepted
    candidate_group_id: 292bf451-8100-4be1-b5f7-dc5f2b086074
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Standard Library Module Adoption: std::fmt for Violation and Settings Formatting: Formatting Implementations Not Panic Execute Fallible

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Rule violation diagnostic definitions across all rule namespaces
- Settings and configuration inspection structures within the linter module

### Rules

- **R-5CC3BB73-001** SHOULD_NOT: Formatting implementations SHOULD_NOT panic or execute fallible operations inside std::fmt::Display or std::fmt::Debug methods.

### Verify

- Discover and execute the project primary compilation and test script to verify that all std::fmt trait implementations compile without warnings.
- Execute the project snapshot test suite to validate that diagnostic violation messages match expected output baselines.

**Accept when:**

- All rule violation types and targeted configuration structures successfully implement std::fmt::Display and compile without formatting errors.
- Snapshot test suites pass with identical diagnostic text output across all covered rule suites.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks validating compilation and trait implementation completeness.
- Verified by: Peer code reviews confirming compliance with std::fmt usage guidelines and absence of ad-hoc string allocations.
- Violation handling: Pull requests introducing rule violations without std::fmt::Display implementations will fail compilation or continuous integration gates.
- Violation handling: Code reviews will reject ad-hoc string concatenation methods in favor of standard formatter implementations.
- Exception process: Exceptions require documented approval from the static analysis architecture team, detailing technical justification where standard formatting traits are insufficient.
</enforcement>
