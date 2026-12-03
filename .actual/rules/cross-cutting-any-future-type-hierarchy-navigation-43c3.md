---
version: 2
name: cross-cutting-any-future-type-hierarchy-navigation-43c3
description: "lsp_types Type Hierarchy Request Delegation via hierarchy_handler: Any Future Type Hierarchy Navigation Capabilities"
metadata:
  actual:
    adr_id: 43c3012f-98db-4ea5-9483-cd8ed05c218d
    status: accepted
    candidate_group_id: e4538974-5913-491e-8748-c5d5723206b6
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/requests/**
---

# lsp_types Type Hierarchy Request Delegation via hierarchy_handler: Any Future Type Hierarchy Navigation Capabilities

Scope: applies to `crates/ty_server/src/server/api/requests/**`.

These rules are ALWAYS ACTIVE for:
- Language server request modules implementing type hierarchy navigation queries
- Handlers consuming lsp_types type hierarchy request structures

### Rules

- **R-43C3012F-001** SHOULD: Any future type hierarchy navigation capabilities introduced to the language server SHOULD adapt their corresponding lsp_types request definitions through the unified hierarchy_handler interface.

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
