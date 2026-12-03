---
version: 2
name: cross-cutting-type-hierarchy-request-handlers-pass-08d9
description: "lsp_types Type Hierarchy Request Delegation via hierarchy_handler: Type Hierarchy Request Handlers Pass Execution"
metadata:
  actual:
    adr_id: 08d9147b-eada-4636-a466-2e5b50ecd8e6
    status: accepted
    candidate_group_id: e4538974-5913-491e-8748-c5d5723206b6
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/requests/**
---

# lsp_types Type Hierarchy Request Delegation via hierarchy_handler: Type Hierarchy Request Handlers Pass Execution

Scope: applies to `crates/ty_server/src/server/api/requests/**`.

These rules are ALWAYS ACTIVE for:
- Language server request modules implementing type hierarchy navigation queries
- Handlers consuming lsp_types type hierarchy request structures

### Rules

- **R-08D9147B-001** MUST: Type hierarchy request handlers MUST pass execution context to hierarchy_handler using SessionSnapshot and Client abstractions to maintain consistent state visibility across navigation requests.

### Verify

- Discover and run the project static analysis and type verification tasks to confirm type conformance for lsp_types handlers.
- Discover and execute test suites covering language server type hierarchy requests to validate subtype and supertype resolution.

**Accept when:**

- Type hierarchy request handlers compile without errors against the locked external protocol library.
- Automated tests for subtype and supertype hierarchy requests pass across all test cases.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks validating static types and running language server test suites.
- Verified by: Peer code review verifying that new type hierarchy requests route through hierarchy_handler.
- Violation handling: Pull requests bypassing hierarchy_handler or deviating from lsp_types request definitions are blocked during review.
- Exception process: Exceptions require approval from server architecture maintainers with documented justification for custom traversal logic.
</enforcement>
