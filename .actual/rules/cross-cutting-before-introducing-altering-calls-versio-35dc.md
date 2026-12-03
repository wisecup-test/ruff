---
version: 2
name: cross-cutting-before-introducing-altering-calls-versio-35dc
description: "Adoption of tracing for Diagnostic Logging and Server Telemetry: Before Introducing Altering Calls Versioned Diagnostic"
metadata:
  actual:
    adr_id: 35dcd214-9cf3-4225-8f48-7a48534bcae4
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

# Adoption of tracing for Diagnostic Logging and Server Telemetry: Before Introducing Altering Calls Versioned Diagnostic

Scope: applies to `crates/ty_server/src/document/**`, `crates/ty_server/src/server/api/requests/**`.

These rules are ALWAYS ACTIVE for:
- Language server document processing and request handling modules requiring diagnostic reporting and error visibility.
- Filesystem path resolution routines encountering external or vendored environment boundaries.

### Rules

- **R-35DCD214-001** MUST: Before introducing or altering calls to versioned diagnostic dependencies, consumers MUST inspect the repository lock artifact to determine the authoritative resolved version and verify that all invoked interfaces exist in that version.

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
