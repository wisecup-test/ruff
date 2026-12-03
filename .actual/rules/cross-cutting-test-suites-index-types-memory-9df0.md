---
version: 2
name: cross-cutting-test-suites-index-types-memory-9df0
description: "static_assertions Compile-Time Type Invariant and Trait Contract Testing: Test Suites Index Types Memory Sensitive"
metadata:
  actual:
    adr_id: 9df04373-584f-4ece-ba7e-8226ac5f61f0
    status: accepted
    candidate_group_id: 862339e4-5ff1-4b08-85ce-90dcb3b9bda5
    evidence:
      source: deep
  scope:
    root: crates/ruff_index
    paths:
      - src/**
---

# static_assertions Compile-Time Type Invariant and Trait Contract Testing: Test Suites Index Types Memory Sensitive

Scope: applies to `crates/ruff_index/src/**`.

These rules are ALWAYS ACTIVE for:
- Unit test modules verifying newtype index definitions, compact primitives, and core data structure layout invariants.
- Types requiring static validation of trait contracts and compiler niche optimization parity.

### Rules

- **R-9DF04373-001** MUST: Test suites for index types and memory-sensitive data structures MUST use static_assertions compile-time macros to enforce type layout invariants and trait contract conformance at build time before evaluating runtime unit tests.

### Verify

- Discover the repository build script or test runner configuration and execute the unit test suite targeting the index crate.
- Execute the repository compile-time verification workflow to confirm that all static assertion macros expand and compile without errors.

**Accept when:**

- The compilation workflow completes without static assertion macro evaluation failures on type size or trait contracts.
- All runtime unit test functions verifying boundary limits and panic expectations pass successfully.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration build pipelines that compile test configurations.
- Verified by: Peer code review auditing new index type definitions for mandatory static layout assertions.
- Violation handling: Compilation failure occurs automatically if a static assertion fails, blocking continuous integration pipelines.
- Violation handling: Pull requests omitting compile-time type assertions for new index primitives are flagged during code review.
- Exception process: Exceptions for non-optimized or dynamic types must be documented in code comments detailing why static layout guarantees are inapplicable.
</enforcement>
