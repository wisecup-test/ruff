---
version: 2
name: cross-cutting-mode-artifact-synchronization-testing-co-4a5c
description: "ruff_dev generate_all::Mode Artifact Synchronization Testing: Consumer Discover Project Dependency Manifest Lock"
metadata:
  actual:
    adr_id: 4a5cce5a-0f0d-41d6-b66b-37e4a2a8f705
    status: accepted
    candidate_group_id: 4bddd7df-b7a9-4028-b023-70d39cb040f1
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# ruff_dev generate_all::Mode Artifact Synchronization Testing: Consumer Discover Project Dependency Manifest Lock

Scope: applies to `crates/ruff_dev/src/**`.

These rules are ALWAYS ACTIVE for:
- Developer tooling modules responsible for generating documentation, schemas, or CLI reference artifacts.
- Unit test suites colocated within artifact generator modules.

### Rules

- **R-4A5CCE5A-001** MUST: The consumer MUST discover the project dependency manifest and lock artifact to resolve exact version specifications prior to modifying or implementing generator testing routines.

### Verify

- Discover the workspace test runner and execute all unit tests located within the developer tooling package.
- Run the project test suite targeting generator modules to verify that all checked-in artifacts pass synchronization checks.

**Accept when:**

- All generator unit test functions execute in check mode and return successful Result statuses.
- No uncommitted modifications or diffs to generated artifacts exist following test execution.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated unit test runs during continuous integration workflows.
- Verified by: Pull request code reviews checking for the presence of check-mode tests in new generator modules.
- Violation handling: Continuous integration failure when any generator unit test detects out-of-sync artifacts.
- Violation handling: Pull request rejection if generator modules lack corresponding unit tests asserting artifact freshness.
- Exception process: Temporary exceptions require written justification approved by repository maintainers with a tracking issue to update the affected generator module.
</enforcement>
