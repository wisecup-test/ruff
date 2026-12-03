---
version: 2
name: cross-cutting-consumer-verify-exact-locked-version-f03e
description: "Adoption of insta Snapshot Testing with Cursor Fixtures for IDE Feature Verification: Consumer Verify Exact Locked Version Snapshot"
metadata:
  actual:
    adr_id: f03e957d-a4fc-4881-b8a9-fcdb7d64375b
    status: accepted
    candidate_group_id: 80d9b532-6016-439f-993c-e891f3f29a84
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of insta Snapshot Testing with Cursor Fixtures for IDE Feature Verification: Consumer Verify Exact Locked Version Snapshot

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- Unit test modules for IDE language features, semantic analysis queries, and code actions that operate on source code coordinates and span ranges.
- Test suites verifying compiler and semantic model diagnostic outputs, completions, renames, and call hierarchies.

### Rules

- **R-F03E957D-001** MUST: The consumer MUST verify the exact locked version of the snapshot testing library from the repository resolution artifact before implementing or modifying snapshot assertions.

### Verify

- Discover the project test runner configuration and execute all unit tests in snapshot verification mode.
- Discover the workspace linting and formatting configuration to ensure test modules conform to established code styling rules.

**Accept when:**

- All automated test suites executing snapshot assertions complete with zero snapshot mismatches across all test modules.
- New language server and IDE feature unit tests implement cursor fixture harnesses and inline snapshot verifications for all supported language constructs.
- Diagnostic formatting renders clear primary and secondary span annotations within all snapshot assertions without hardcoded file system paths.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline executing the repository test runner in strict snapshot verification mode.
- Verified by: Peer code reviews verifying cursor harness usage and reviewing snapshot diff validity.
- Violation handling: Pull requests introducing unreviewed snapshot updates or failing snapshot assertions are automatically blocked by continuous integration.
- Violation handling: Test modules omitting cursor harnesses for position-dependent queries must be revised before merge approval.
- Exception process: Deviations from snapshot verification require formal architecture review and documentation detailing why structural assertion is necessary.
- Exception process: Temporary exemptions must specify an expiration milestone and issue tracking ticket.
</enforcement>
