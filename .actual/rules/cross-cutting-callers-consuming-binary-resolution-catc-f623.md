---
version: 2
name: cross-cutting-callers-consuming-binary-resolution-catc-f623
description: "Public Binary Resolution Contract via find_ruff_bin and RuffNotFound: Callers Consuming Binary Resolution Catch Ruffnotfound"
metadata:
  actual:
    adr_id: f623b3d9-5f61-4eb1-a61b-964bfdbbe7b1
    status: accepted
    candidate_group_id: cf712404-a36d-4b9f-bd09-c22da4a8dc52
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - python/ruff/**
---

# Public Binary Resolution Contract via find_ruff_bin and RuffNotFound: Callers Consuming Binary Resolution Catch Ruffnotfound

Scope: applies to `python/ruff/**`.

These rules are ALWAYS ACTIVE for:
- Public API boundaries requiring programmatic resolution of the underlying executable path.
- Module contracts handling missing executable conditions across runtime environments.

### Rules

- **R-F623B3D9-001** SHOULD: Callers consuming binary resolution SHOULD catch RuffNotFound explicitly rather than intercepting generic system exceptions.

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
