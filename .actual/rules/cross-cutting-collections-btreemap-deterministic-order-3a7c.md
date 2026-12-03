---
version: 2
name: cross-cutting-collections-btreemap-deterministic-order-3a7c
description: "Adoption of std::collections::BTreeMap for Deterministic Ordered Collections: Developers Not Use Non Deterministic Hashed"
metadata:
  actual:
    adr_id: 3a7c1ed1-b71d-4315-a023-ccb571764478
    status: accepted
    candidate_group_id: 36b1130b-cc2b-4bdd-bb19-ba9c9f1a4a08
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of std::collections::BTreeMap for Deterministic Ordered Collections: Developers Not Use Non Deterministic Hashed

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Diagnostic output formatting and grouped emission routines.
- Source suppression parsing, directive mapping, and inline exemption tables.
- AST rule evaluation passes where iteration sequence influences emitted diagnostics.

### Rules

- **R-3A7C1ED1-001** MUST_NOT: Developers MUST_NOT use non-deterministic hashed collections for diagnostic emission, suppression line mappings, or serialized test snapshots where output stability is required.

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
