---
version: 2
name: cross-cutting-callers-not-access-indexvec-indexslice-72a7
description: "ruff_index Type-Safe Newtype Indexing: Callers Not Access Indexvec Indexslice Instances"
metadata:
  actual:
    adr_id: 72a70589-327e-441f-b72b-8e1d7b206a6d
    status: accepted
    candidate_group_id: a676f00c-6e4f-46d6-9529-912adf197239
    evidence:
      source: deep
  scope:
    root: crates/ruff_index
    paths:
      - src/**
---

# ruff_index Type-Safe Newtype Indexing: Callers Not Access Indexvec Indexslice Instances

Scope: applies to `crates/ruff_index/src/**`.

These rules are ALWAYS ACTIVE for:
- Domain models and compilation structures requiring index-based lookup, contiguous storage, and cross-reference validation
- Type-safe key definitions for domain-specific collections and vectors

### Rules

- **R-72A70589-001** MUST_NOT: Callers MUST NOT access IndexVec or IndexSlice instances using raw primitive integer indices or mismatched index types.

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
