---
version: 2
name: cross-cutting-renderer-implementation-provide-configur-103a
description: "ruff_annotate_snippets Diagnostic Renderer API Contract: Renderer Implementation Provide Configurable Options Term"
metadata:
  actual:
    adr_id: 103a2cbc-3cd5-460a-afc1-579aefae0026
    status: accepted
    candidate_group_id: 02291779-fef5-4bcc-a354-f9796adac722
    evidence:
      source: deep
  scope:
    root: crates/ruff_annotate_snippets
    paths:
      - src/**
---

# ruff_annotate_snippets Diagnostic Renderer API Contract: Renderer Implementation Provide Configurable Options Term

Scope: applies to `crates/ruff_annotate_snippets/src/**`.

These rules are ALWAYS ACTIVE for:
- Public API consumers and internal modules constructing or rendering annotated code snippets and diagnostic messages.
- Diagnostic output subsystems generating terminal-formatted or plain-text diagnostic annotations.

### Rules

- **R-103A2CBC-001** SHOULD: The Renderer implementation SHOULD provide configurable options for term_width and anonymized_line_numbers to control output layout across target environments.

### Verify

- Discover and execute the repository unit and integration test suites validating snippet rendering behavior across plain and styled outputs.
- Discover and run the project code formatting and lint verification tasks to confirm public API signatures adhere to workspace standards.

**Accept when:**

- Snippet rendering tests pass across plain and styled emission modes without formatting regressions.
- Public API contracts for Renderer, Message, and DisplayList conform to workspace design and documentation criteria.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test pipelines verifying snippet rendering contracts.
- Verified by: Peer code review for changes affecting public module exports and renderer interfaces.
- Violation handling: Build and test suite failures block integration of non-compliant public API modifications.
- Violation handling: Code review revisions require alignment with Renderer and Message contract standards.
- Exception process: Proposals for bypassing the public snippet contract must be submitted to the core architecture maintainers with documented justification.
</enforcement>
