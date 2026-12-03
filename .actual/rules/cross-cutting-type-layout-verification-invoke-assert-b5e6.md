---
version: 2
name: cross-cutting-type-layout-verification-invoke-assert-b5e6
description: "static_assertions Compile-Time Type Invariant and Trait Contract Testing: Type Layout Verification Invoke Assert Size"
metadata:
  actual:
    adr_id: b5e626c1-0081-417e-93e2-3f1714f9103c
    status: accepted
    candidate_group_id: 862339e4-5ff1-4b08-85ce-90dcb3b9bda5
    evidence:
      source: deep
  scope:
    root: crates/ruff_index
    paths:
      - src/**
---

# static_assertions Compile-Time Type Invariant and Trait Contract Testing: Type Layout Verification Invoke Assert Size

Scope: applies to `crates/ruff_index/src/**`.

These rules are ALWAYS ACTIVE for:
- Unit test modules verifying newtype index definitions, compact primitives, and core data structure layout invariants.
- Types requiring static validation of trait contracts and compiler niche optimization parity.

### Rules

- **R-B5E626C1-001** MUST: Type layout verification MUST invoke assert_eq_size to validate that optional wrapper variants maintain equal size with the underlying index type through niche value optimization.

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
