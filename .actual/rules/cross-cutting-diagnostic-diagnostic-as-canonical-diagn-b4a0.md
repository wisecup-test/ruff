---
version: 2
name: cross-cutting-diagnostic-diagnostic-as-canonical-diagn-b4a0
description: "Adoption of ruff_db::diagnostic::Diagnostic as the Canonical Diagnostic Representation: Prior Introducing Dependencies Consuming Versioned Internal"
metadata:
  actual:
    adr_id: b4a0c4ab-f090-4529-ab6d-ea5ee08bc81b
    status: accepted
    candidate_group_id: a9483b15-c79b-4214-8bbc-31eb8502a212
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of ruff_db::diagnostic::Diagnostic as the Canonical Diagnostic Representation: Prior Introducing Dependencies Consuming Versioned Internal

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- All linter rule implementations producing source code violations.
- Fix generation and source modification transformers attaching edits to reported errors.
- Output formatters, message emitters, and snapshot test harnesses consuming diagnostic objects.
- Configuration and manifest linters reporting workspace diagnostics.

### Rules

- **R-B4A0C4AB-001** MUST: Prior to introducing dependencies or consuming versioned internal libraries, developers MUST discover the project manifest and repository resolution artifact to verify the exact resolved version of internal and external workspace packages.

### Verify

- Discover and execute the project test runner commands from repository configuration to run all diagnostic unit and integration test suites.
- Discover and run the project static analysis and linting verification commands to validate compliance across rule packages.

**Accept when:**

- All unit, integration, and snapshot tests pass across all rule and diagnostic emitter modules when executed via discovered project test suites.
- New and modified analysis rules construct and emit ruff_db::diagnostic::Diagnostic instances matching canonical schema expectations without type divergence.
- Fix generation routines successfully attach structured edits to ruff_db::diagnostic::Diagnostic records that resolve safely when applied to target sources.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suite executions ensuring all rules produce canonical diagnostic instances.
- Verified by: Static type checking validating that rule engines and emitters strictly interface via ruff_db::diagnostic::Diagnostic contracts.
- Verified by: Peer code reviews on all modifications affecting diagnostic data models or fix generation APIs.
- Violation handling: Pull requests introducing custom error structs in place of the canonical diagnostic model will be blocked during code review.
- Violation handling: CI test failures on diagnostic schema divergence or serialization contract violations prevent merging.
- Exception process: Architectural review must approve any alternative diagnostic structure that bypasses the central diagnostic model.
- Exception process: Temporary deviations must be documented in code comments detailing why the canonical diagnostic representation is insufficient.
</enforcement>
