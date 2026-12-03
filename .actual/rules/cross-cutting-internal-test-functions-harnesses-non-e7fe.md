---
version: 2
name: cross-cutting-internal-test-functions-harnesses-non-e7fe
description: "anyhow Library Adoption for Flexible Error Handling and Test Propagation: Internal Test Functions Harnesses Non Contractual"
metadata:
  actual:
    adr_id: e7feccdd-485d-4706-89d6-db6a68061a31
    status: accepted
    candidate_group_id: c7a811f5-35d2-4795-9981-4d57cbb1a8e7
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# anyhow Library Adoption for Flexible Error Handling and Test Propagation: Internal Test Functions Harnesses Non Contractual

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Internal test modules, test runners, and rule verification suites across the workspace.
- Internal helper modules and diagnostic utilities where callers do not require programmatic error discrimination.

### Rules

- **R-E7FECCDD-001** MUST: Internal test functions, test harnesses, and non-contractual helper utilities MUST use anyhow::Result as their standardized return type for fallible operations.

### Verify

- Discover the repository build and test orchestration system, then execute the automated test runner targeting test suites and helper modules.
- Discover the static analysis toolchain configured in the repository and verify that anyhow::Result remains confined to internal modules and test harnesses.

**Accept when:**

- All test cases returning anyhow::Result compile successfully and pass verification suites.
- No public API surface or exported crate interface exposes dynamic anyhow error types.
- The resolved dependency version of the error handling library matches the authoritative lock artifact.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated test runs validating all test harnesses and helper modules.
- Verified by: Code review verifying that dynamic error types remain confined to internal modules and test suites.
- Violation handling: Flag and block merge requests that expose anyhow::Result across public crate boundaries.
- Violation handling: Require refactoring of non-compliant public signatures to use explicit domain error types.
- Exception process: Submit an architectural exception request documenting why typed error variants cannot be employed at a boundary interface.
- Exception process: Obtain approval from project maintainers prior to merging deviations from error propagation boundaries.
</enforcement>
