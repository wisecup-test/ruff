---
version: 2
name: cross-cutting-borrow-cow-request-handling-public-53f3
description: "Adoption of std::borrow::Cow for Request Handling: Public Signatures Request Processing Modules Accept"
metadata:
  actual:
    adr_id: 53f3f59a-3bc9-49b3-acff-fce47b0dc00b
    status: accepted
    candidate_group_id: dac40dcd-2992-4d5e-a7e2-a317bd30ade3
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/requests/**
---

# Adoption of std::borrow::Cow for Request Handling: Public Signatures Request Processing Modules Accept

Scope: applies to `crates/ty_server/src/server/api/requests/**`.

These rules are ALWAYS ACTIVE for:
- All language server API request handler modules interacting with document snapshots and project databases.
- Intermediate data transformations where source text can remain unmutated for query responses.

### Rules

- **R-53F3F59A-001** SHOULD: Public API signatures in request processing modules SHOULD accept borrowed references and yield std::borrow::Cow to provide callers flexibility between borrowed and owned allocations.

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
