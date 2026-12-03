---
version: 2
name: cross-cutting-internal-utilities-attach-dynamic-contex-95d4
description: "anyhow Library Adoption for Flexible Error Handling and Test Propagation: Internal Utilities Attach Dynamic Contextual Diagnostic"
metadata:
  actual:
    adr_id: 95d41d02-8e56-4dcd-ba42-c0e7fe761ab6
    status: accepted
    candidate_group_id: c7a811f5-35d2-4795-9981-4d57cbb1a8e7
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# anyhow Library Adoption for Flexible Error Handling and Test Propagation: Internal Utilities Attach Dynamic Contextual Diagnostic

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Internal test modules, test runners, and rule verification suites across the workspace.
- Internal helper modules and diagnostic utilities where callers do not require programmatic error discrimination.

### Rules

- **R-95D41D02-001** MAY: Internal utilities MAY attach dynamic contextual diagnostic messages to anyhow error instances when investigating complex test failure paths.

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
