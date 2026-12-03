---
version: 2
name: cross-cutting-internal-graph-traversal-symbol-resoluti-977b
description: "Adoption of lsp_types for Call Hierarchy Protocol Requests: Internal Graph Traversal Symbol Resolution Logic"
metadata:
  actual:
    adr_id: 977b38ab-d389-4e4b-9060-b32fcc629193
    status: accepted
    candidate_group_id: 165f2a5b-e15b-45d6-aa41-e78c7f780573
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/requests/**
---

# Adoption of lsp_types for Call Hierarchy Protocol Requests: Internal Graph Traversal Symbol Resolution Logic

Scope: applies to `crates/ty_server/src/server/api/requests/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of incoming and outgoing call hierarchy request handlers in server API modules.
- Transformations converting internal call hierarchy items to protocol responses.

### Rules

- **R-977B38AB-001** MUST: Internal graph traversal and symbol resolution logic MUST remain separated from lsp_types data structures until final protocol item conversion.

### Verify

- Discover and execute the project test runner to validate request handler integration tests covering incoming and outgoing call hierarchies.
- Discover and execute the project static analyzer to enforce type checking and linting rules across server request modules.
- Discover and run the project build script to ensure schema compatibility across all protocol bindings.

**Accept when:**

- All unit and integration tests covering incoming and outgoing call hierarchy request handlers pass without errors.
- Static type checking and compiler verification succeed with zero warnings or errors across server request modules.
- Call hierarchy responses successfully validate against protocol schema specifications.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration pipelines executing compilation and test suites for server modules.
- Verified by: Pull request code reviews verifying adherence to protocol request types and snapshot access patterns.
- Violation handling: Pull requests bypassing lsp_types request structures or snapshot access must be blocked from merging until corrected.
- Violation handling: Static analysis or compiler errors caused by improper item conversions result in immediate build failures.
- Exception process: Exceptions for custom non-standard protocol extensions must be documented and approved by the architecture review team.
</enforcement>
