---
version: 2
name: cross-cutting-internal-server-components-that-convert-decc
description: "Adoption of lsp_types for Language Server Protocol Data Modeling: Internal Server Components That Convert Between"
metadata:
  actual:
    adr_id: deccd211-228a-402e-bfb3-76d55c0436ce
    status: accepted
    candidate_group_id: 31694a7f-6b01-4b13-9177-2cf867fedd82
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/document/**
      - src/session/**
---

# Adoption of lsp_types for Language Server Protocol Data Modeling: Internal Server Components That Convert Between

Scope: applies to `crates/ty_server/src/document/**`, `crates/ty_server/src/session/**`.

These rules are ALWAYS ACTIVE for:
- Language server protocol handling modules and session options components
- Document range calculations and URI resolution workflows across editor boundaries

### Rules

- **R-DECCD211-001** SHOULD: Internal server components that convert between local file system paths and protocol URIs SHOULD encapsulate translation logic in dedicated conversion helper functions returning lsp_types::Uri.

### Verify

- Discover and run the project's compilation check task to verify that all lsp_types references and trait implementations resolve without errors.
- Discover and run the repository's automated test suite to confirm that session configuration and document range conversions pass all protocol verification tests.
- Discover and execute the project's static analysis and linting verification tasks to ensure compliance with workspace type standards.

**Accept when:**

- The project compiles cleanly with all lsp_types data structures and URI conversions resolving without type errors.
- Automated unit and integration test suites for session options and document ranges execute successfully.
- All protocol translation modules correctly serialize and deserialize protocol messages in conformance with expected editor formats.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration pipelines executing compilation, static analysis, and automated test checks on every pull request.
- Verified by: Peer code reviews verifying that protocol data structures adhere to lsp_types without introducing redundant custom abstractions.
- Violation handling: Pull requests introducing duplicate protocol types or bypassing lsp_types::Uri will fail review and automated checks, blocking merge until remediated.
- Exception process: Exceptions require documented justification demonstrating why a specialized protocol extension or alternative representation is strictly required, approved by the architecture maintainers.
</enforcement>
