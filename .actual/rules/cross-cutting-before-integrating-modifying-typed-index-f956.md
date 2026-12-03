---
version: 2
name: cross-cutting-before-integrating-modifying-typed-index-f956
description: "ruff_index Type-Safe Newtype Indexing: Before Integrating Modifying Typed Indexing Components"
metadata:
  actual:
    adr_id: f9560f7d-4fb5-41d4-8bf5-6e01259ee6b3
    status: accepted
    candidate_group_id: a676f00c-6e4f-46d6-9529-912adf197239
    evidence:
      source: deep
  scope:
    root: crates/ruff_index
    paths:
      - src/**
---

# ruff_index Type-Safe Newtype Indexing: Before Integrating Modifying Typed Indexing Components

Scope: applies to `crates/ruff_index/src/**`.

These rules are ALWAYS ACTIVE for:
- Domain models and compilation structures requiring index-based lookup, contiguous storage, and cross-reference validation
- Type-safe key definitions for domain-specific collections and vectors

### Rules

- **R-F9560F7D-001** MUST: Before integrating or modifying typed indexing components, engineers MUST discover the workspace lock file and resolve the exact locked version of all relevant crates.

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
