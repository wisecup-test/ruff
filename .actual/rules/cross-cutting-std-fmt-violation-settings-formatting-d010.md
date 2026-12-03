---
version: 2
name: cross-cutting-std-fmt-violation-settings-formatting-d010
description: "Standard Library Module Adoption: std::fmt for Violation and Settings Formatting: Consumers Inspect Repository Dependency Manifest Resolution"
metadata:
  actual:
    adr_id: d010c61a-e97f-4bbc-8efb-87c566cdf545
    status: accepted
    candidate_group_id: 292bf451-8100-4be1-b5f7-dc5f2b086074
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Standard Library Module Adoption: std::fmt for Violation and Settings Formatting: Consumers Inspect Repository Dependency Manifest Resolution

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Rule violation diagnostic definitions across all rule namespaces
- Settings and configuration inspection structures within the linter module

### Rules

- **R-D010C61A-001** MUST: Consumers MUST inspect the repository dependency manifest and resolution lock artifact to verify the active language toolchain version and standard library compatibility prior to introducing or modifying formatting trait implementations.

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
