---
version: 2
name: cross-cutting-custom-index-types-generated-via-e6f8
description: "ruff_index Type-Safe Newtype Indexing: Custom Index Types Generated Via Newtype"
metadata:
  actual:
    adr_id: e6f8baac-bf68-4f17-9e15-003c0932f27d
    status: accepted
    candidate_group_id: a676f00c-6e4f-46d6-9529-912adf197239
    evidence:
      source: deep
  scope:
    root: crates/ruff_index
    paths:
      - src/**
---

# ruff_index Type-Safe Newtype Indexing: Custom Index Types Generated Via Newtype

Scope: applies to `crates/ruff_index/src/**`.

These rules are ALWAYS ACTIVE for:
- Domain models and compilation structures requiring index-based lookup, contiguous storage, and cross-reference validation
- Type-safe key definitions for domain-specific collections and vectors

### Rules

- **R-E6F8BAAC-001** MUST: All custom index types generated via the newtype_index macro MUST implement the Idx trait to support conversion between the strongly typed index and primitive integer types.

### Verify

- echo "Discover workspace build configuration and execute unit test suites for typed indexing modules"
- echo "Inspect static assertion tests to confirm memory layout and niche optimization requirements pass"

**Accept when:**

- All unit tests for typed index creation, bounds checking, and collection indexing pass successfully.
- Static assertions verifying size equivalence of optional typed index representations pass without error.
- Type checks prevent invalid cross-index assignments at compilation.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test execution and static assertion checks.
- Verified by: Code reviews validating that domain models do not use raw primitive integers for entity indexing.
- Violation handling: Pull requests containing raw integer indices for domain entities will be rejected during code review.
- Violation handling: Build failures caused by type mismatches or violated static assertions block integration.
- Exception process: Exceptions for external boundary translation layers require review and approval by domain architecture leads.
</enforcement>
