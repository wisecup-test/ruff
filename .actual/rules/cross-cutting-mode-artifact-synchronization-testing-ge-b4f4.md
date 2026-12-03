---
version: 2
name: cross-cutting-mode-artifact-synchronization-testing-ge-b4f4
description: "ruff_dev generate_all::Mode Artifact Synchronization Testing: Generator Test Functions Return Result Type"
metadata:
  actual:
    adr_id: b4f45e69-cc24-4bf0-82ab-4f08fdf3a4b5
    status: accepted
    candidate_group_id: 4bddd7df-b7a9-4028-b023-70d39cb040f1
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# ruff_dev generate_all::Mode Artifact Synchronization Testing: Generator Test Functions Return Result Type

Scope: applies to `crates/ruff_dev/src/**`.

These rules are ALWAYS ACTIVE for:
- Developer tooling modules responsible for generating documentation, schemas, or CLI reference artifacts.
- Unit test suites colocated within artifact generator modules.

### Rules

- **R-B4F45E69-001** MUST: Generator test functions MUST return a Result type or employ assertion checks that immediately propagate errors when an artifact mismatch is detected.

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
