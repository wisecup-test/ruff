---
version: 2
name: cross-cutting-positional-coordinate-accessors-document-b793
description: "Adoption of tracing for Diagnostic Logging and Server Telemetry: Positional Coordinate Accessors Document Range Boundary"
metadata:
  actual:
    adr_id: b793803f-10bd-4e3a-b3c1-6d65ad842727
    status: accepted
    candidate_group_id: 4f699318-ea23-41c6-bb8e-5ae5c2b44210
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/document/**
      - src/server/api/requests/**
---

# Adoption of tracing for Diagnostic Logging and Server Telemetry: Positional Coordinate Accessors Document Range Boundary

Scope: applies to `crates/ty_server/src/document/**`, `crates/ty_server/src/server/api/requests/**`.

These rules are ALWAYS ACTIVE for:
- Language server document processing and request handling modules requiring diagnostic reporting and error visibility.
- Filesystem path resolution routines encountering external or vendored environment boundaries.

### Rules

- **R-B793803F-001** MUST_NOT: Positional coordinate accessors and document range boundary queries MUST NOT be substituted for operational telemetry spans.

### Verify

- Discover the project test runner from repository configuration and execute tests covering document range calculations and request handling.
- Discover the linting suite from repository configuration and verify that diagnostic logging adheres to project conventions.

**Accept when:**

- All document range tests pass without triggering unexpected diagnostic logging output.
- Diagnostic warning macros in path resolution modules compile cleanly and record path context as structured fields.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suite execution in continuous integration verifying diagnostic emission.
- Verified by: Static code review ensuring range calculations remain unencumbered by unnecessary tracing spans.
- Violation handling: Pull requests containing unapproved logging mechanisms or excessive span allocations on coordinate math will be blocked at code review.
- Violation handling: Static analysis violations will fail continuous integration checks.
- Exception process: Submit an architectural variance request documented in code review describing why custom telemetry is required.
- Exception process: Obtain approval from the technical lead prior to merging.
</enforcement>
