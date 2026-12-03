---
version: 2
name: cross-cutting-before-implementing-modifying-code-that-d9a0
description: "lsp_types Type Hierarchy Request Delegation via hierarchy_handler: Before Implementing Modifying Code That References"
metadata:
  actual:
    adr_id: d9a03ded-1bd5-4594-bed5-efebb99f0d2b
    status: accepted
    candidate_group_id: e4538974-5913-491e-8748-c5d5723206b6
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/requests/**
---

# lsp_types Type Hierarchy Request Delegation via hierarchy_handler: Before Implementing Modifying Code That References

Scope: applies to `crates/ty_server/src/server/api/requests/**`.

These rules are ALWAYS ACTIVE for:
- Language server request modules implementing type hierarchy navigation queries
- Handlers consuming lsp_types type hierarchy request structures

### Rules

- **R-D9A03DED-001** MUST: Before implementing or modifying code that references external library types, the consumer MUST inspect the project dependency manifest and resolved lock artifact to verify the exact locked version of lsp_types and its public API contract.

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
