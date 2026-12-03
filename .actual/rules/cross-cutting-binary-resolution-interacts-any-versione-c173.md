---
version: 2
name: cross-cutting-binary-resolution-interacts-any-versione-c173
description: "Public Binary Resolution Contract via find_ruff_bin and RuffNotFound: Binary Resolution Interacts Any Versioned Project"
metadata:
  actual:
    adr_id: c173649f-0dd2-432b-98e1-4df6f14a15e8
    status: accepted
    candidate_group_id: cf712404-a36d-4b9f-bd09-c22da4a8dc52
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - python/ruff/**
---

# Public Binary Resolution Contract via find_ruff_bin and RuffNotFound: Binary Resolution Interacts Any Versioned Project

Scope: applies to `python/ruff/**`.

These rules are ALWAYS ACTIVE for:
- Public API boundaries requiring programmatic resolution of the underlying executable path.
- Module contracts handling missing executable conditions across runtime environments.

### Rules

- **R-C173649F-001** MUST: If binary resolution interacts with any versioned project dependency, the consumer MUST inspect the repository lock artifact to verify the exact resolved version prior to execution.

### Verify

- Discover and run the project test runner to execute unit test suites covering binary discovery and exception handling.
- Discover and execute the project contract validation suite to ensure public exports remain stable.

**Accept when:**

- Verification test suites pass confirming that find_ruff_bin returns valid executable paths when present.
- Verification test suites pass confirming that RuffNotFound is raised with inspected candidate paths when the target executable is absent.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test pipelines executing public API contract test suites across target platforms.
- Verified by: Code review checks validating that external calls route through the designated resolution interface.
- Violation handling: Pull requests bypassing the resolution interface or exposing raw operating system errors are blocked until compliant contracts are used.
- Exception process: Exceptions require formal architectural review documenting why the standard resolution interface cannot discover the required target.
</enforcement>
