---
version: 2
name: cross-cutting-borrow-cow-request-handling-handlers-d08a
description: "Adoption of std::borrow::Cow for Request Handling: Handlers Instantiate Cow Borrowed Unmodified References"
metadata:
  actual:
    adr_id: d08a13e8-b359-40df-8c6b-9b57c9f7dd9f
    status: accepted
    candidate_group_id: dac40dcd-2992-4d5e-a7e2-a317bd30ade3
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/requests/**
---

# Adoption of std::borrow::Cow for Request Handling: Handlers Instantiate Cow Borrowed Unmodified References

Scope: applies to `crates/ty_server/src/server/api/requests/**`.

These rules are ALWAYS ACTIVE for:
- All language server API request handler modules interacting with document snapshots and project databases.
- Intermediate data transformations where source text can remain unmutated for query responses.

### Rules

- **R-D08A13E8-001** SHOULD: Handlers SHOULD instantiate Cow::Borrowed for unmodified references and transition to Cow::Owned only when text mutation, normalization, or ownership transfer to downstream response structures is required.

### Verify

- Discover and run the project static analysis and linting scripts to verify compliance with memory borrowing patterns.
- Discover and execute the test suite covering server request handlers to ensure zero regressions in response formatting.

**Accept when:**

- Static analysis and test verification suites complete with zero warnings or errors.
- All modified request handlers return std::borrow::Cow without unnecessary allocations for read operations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing repository test and verification tasks.
- Verified by: Peer code review verifying that request handlers prioritize borrowed data before allocating owned instances.
- Violation handling: Pull requests introducing unconditional allocations where std::borrow::Cow is applicable will be blocked during review.
- Exception process: Exceptions must be documented in code comments explaining why lifetime constraints or third-party serialization boundaries necessitate owned data structures.
</enforcement>
