---
version: 2
name: cross-cutting-collections-btreemap-deterministic-order-2924
description: "Adoption of std::collections::BTreeMap for Deterministic Ordered Collections: Developers Inspect Project Lock Resolution Artifact"
metadata:
  actual:
    adr_id: 2924c8f8-215f-4961-a7a0-6bad0d3d21b0
    status: accepted
    candidate_group_id: 36b1130b-cc2b-4bdd-bb19-ba9c9f1a4a08
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of std::collections::BTreeMap for Deterministic Ordered Collections: Developers Inspect Project Lock Resolution Artifact

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Diagnostic output formatting and grouped emission routines.
- Source suppression parsing, directive mapping, and inline exemption tables.
- AST rule evaluation passes where iteration sequence influences emitted diagnostics.

### Rules

- **R-2924C8F8-001** MUST: Developers MUST inspect the project lock or resolution artifact to confirm resolved dependency specifications before introducing or modifying dependencies.

### Verify

- Discover the workspace test runner from the repository configuration and execute the test suite across diagnostic and suppression modules.
- Discover the workspace linting and static analysis scripts from the build configuration and verify that collection usage complies with deterministic ordering policies.

**Accept when:**

- All unit tests and snapshot assertion suites pass with identical serialized outputs across repeated runs.
- Static verification scripts complete with zero violations regarding collection usage in diagnostic pipelines.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites executing snapshot comparison tests.
- Verified by: Code review checks validating collection choices in new diagnostic emitters and rule implementations.
- Violation handling: Pull requests introducing non-deterministic collections into diagnostic-facing or snapshot-verified pipelines are blocked until resolved.
- Violation handling: Test snapshot discrepancies caused by unstable collection traversal will trigger automated build failure.
- Exception process: Submit an architectural review request with benchmark data demonstrating significant performance gains and proof that ordering is non-observable.
</enforcement>
