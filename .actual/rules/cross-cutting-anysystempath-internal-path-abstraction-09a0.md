---
version: 2
name: cross-cutting-anysystempath-internal-path-abstraction-09a0
description: "system::AnySystemPath Internal Path Abstraction Module: Notification Handlers Processing File Change Events"
metadata:
  actual:
    adr_id: 09a0a81f-509e-4d0a-a58e-23ceb8e4e09a
    status: accepted
    candidate_group_id: 6007e4a0-2845-4192-8f5b-8e8f8079b437
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/**
---

# system::AnySystemPath Internal Path Abstraction Module: Notification Handlers Processing File Change Events

Scope: applies to `crates/ty_server/src/**`.

These rules are ALWAYS ACTIVE for:
- Document management and in-memory representation components.
- Filesystem event and watched-file notification handling routines.
- Protocol uniform resource identifier to internal filesystem path conversion boundaries.

### Rules

- **R-09A0A81F-001** SHOULD: Notification handlers processing file change events SHOULD correlate incoming filesystem event payloads directly into AnySystemPath before dispatching to session clients and document stores.

### Verify

- Discover and execute the project primary test runner to ensure all document path normalization and file event notification suites pass.
- Discover and run the workspace static analysis and linting verification commands to validate compliance with internal path abstraction boundaries.

**Accept when:**

- All automated test suites verifying document resolution, path conversion, and watched file change notifications execute successfully.
- No static analysis violations or direct raw filesystem path manipulations are detected within document and notification modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suite execution covering document path conversion and notification handling.
- Verified by: Static analysis and code review checks verifying that document keys and path operations use the AnySystemPath module.
- Violation handling: Pull requests introducing raw path strings or unvalidated uniform resource identifier operations are rejected at code review.
- Violation handling: Static analysis failures block continuous integration merges until path operations conform to the AnySystemPath abstraction.
- Exception process: Submit an architectural exception request detailing why the component cannot utilize AnySystemPath.
- Exception process: Obtain approval from the core server maintainers before introducing alternative path representation primitives.
</enforcement>
