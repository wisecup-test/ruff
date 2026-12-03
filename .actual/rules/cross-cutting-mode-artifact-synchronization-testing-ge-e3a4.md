---
version: 2
name: cross-cutting-mode-artifact-synchronization-testing-ge-e3a4
description: "ruff_dev generate_all::Mode Artifact Synchronization Testing: Generator Test Suites Support Environment Variable"
metadata:
  actual:
    adr_id: e3a49929-40b5-4e02-b8a3-d31ffb3184ae
    status: accepted
    candidate_group_id: 4bddd7df-b7a9-4028-b023-70d39cb040f1
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# ruff_dev generate_all::Mode Artifact Synchronization Testing: Generator Test Suites Support Environment Variable

Scope: applies to `crates/ruff_dev/src/**`.

These rules are ALWAYS ACTIVE for:
- Developer tooling modules responsible for generating documentation, schemas, or CLI reference artifacts.
- Unit test suites colocated within artifact generator modules.

### Rules

- **R-E3A49929-001** SHOULD: Generator test suites SHOULD support an environment variable override that switches execution mode from Mode::Check to Mode::Write to facilitate intentional artifact regeneration.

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
