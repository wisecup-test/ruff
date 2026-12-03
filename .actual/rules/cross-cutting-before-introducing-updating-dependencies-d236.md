---
version: 2
name: cross-cutting-before-introducing-updating-dependencies-d236
description: "Adoption of Strum for Compile-Time Enum Iteration: Before Introducing Updating Dependencies Strum Related"
metadata:
  actual:
    adr_id: d23624be-5124-4753-b9e2-60c84d6c6cf2
    status: accepted
    candidate_group_id: db4f42f2-b1b6-469c-aa5d-81a4ea7f9b2f
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of Strum for Compile-Time Enum Iteration: Before Introducing Updating Dependencies Strum Related

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Domain enumerations requiring exhaustive traversal, registry reflection, selector resolution, or automated property testing across workspace crates.

### Rules

- **R-D23624BE-001** MUST: Before introducing or updating dependencies on Strum or related procedural macro libraries, the consumer MUST inspect the repository dependency manifest and locked resolution artifact to determine the exact resolved library version and verify API compatibility against official documentation.

### Verify

- Discover the repository build and test runner scripts from the manifest and run the unit test suite verifying enum iteration coverage.
- Discover the repository linter and test command to execute exhaustive enum round-trip and documentation tests.

**Accept when:**

- All domain enumerations requiring exhaustive traversal derive the EnumIter procedural macro from the Strum library.
- No manually maintained variant arrays or collections exist for domain enumerations implementing EnumIter.
- Repository test suites discover and validate all enum variants through IntoEnumIterator traversal without hardcoded variant lists.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing repository test suites and static analysis linters.
- Verified by: Mandatory peer code review for changes affecting domain enumeration definitions and macro derives.
- Violation handling: Pull requests introducing manual variant lists or omitting EnumIter on traversable domain enumerations are blocked from merging.
- Violation handling: Violations identified in existing code are tracked as technical debt issues for refactoring.
- Exception process: Exceptions require architectural review and explicit justification documented in the pull request explaining why procedural macro derivation is unfeasible.
</enforcement>
