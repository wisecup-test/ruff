---
version: 2
name: cross-cutting-consumers-inspect-workspace-dependency-c-712c
description: "ruff_annotate_snippets Diagnostic Renderer API Contract: Consumers Inspect Workspace Dependency Configuration Verify"
metadata:
  actual:
    adr_id: 712ca7da-8919-43c6-8a94-b742963143bd
    status: accepted
    candidate_group_id: 02291779-fef5-4bcc-a354-f9796adac722
    evidence:
      source: deep
  scope:
    root: crates/ruff_annotate_snippets
    paths:
      - src/**
---

# ruff_annotate_snippets Diagnostic Renderer API Contract: Consumers Inspect Workspace Dependency Configuration Verify

Scope: applies to `crates/ruff_annotate_snippets/src/**`.

These rules are ALWAYS ACTIVE for:
- Public API consumers and internal modules constructing or rendering annotated code snippets and diagnostic messages.
- Diagnostic output subsystems generating terminal-formatted or plain-text diagnostic annotations.

### Rules

- **R-712CA7DA-001** MUST: Consumers MUST inspect the workspace dependency configuration to verify and resolve the exact locked version of the snippet rendering module prior to consumption.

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
