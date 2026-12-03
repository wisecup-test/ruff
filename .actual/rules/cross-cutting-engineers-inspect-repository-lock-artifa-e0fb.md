---
version: 2
name: cross-cutting-engineers-inspect-repository-lock-artifa-e0fb
description: "anyhow Library Adoption for Flexible Error Handling and Test Propagation: Engineers Inspect Repository Lock Artifact Determine"
metadata:
  actual:
    adr_id: e0fb1953-92e2-4399-8c6f-6cc499d74251
    status: accepted
    candidate_group_id: c7a811f5-35d2-4795-9981-4d57cbb1a8e7
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# anyhow Library Adoption for Flexible Error Handling and Test Propagation: Engineers Inspect Repository Lock Artifact Determine

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Internal test modules, test runners, and rule verification suites across the workspace.
- Internal helper modules and diagnostic utilities where callers do not require programmatic error discrimination.

### Rules

- **R-E0FB1953-001** MUST: Engineers MUST inspect the repository lock artifact to determine the exact resolved version of the error handling library prior to applying its APIs.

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
