---
version: 2
name: cross-cutting-domain-message-entities-encapsulate-snip-a762
description: "ruff_annotate_snippets Domain Model Architecture: Domain Message Entities Encapsulate Snippet Content"
metadata:
  actual:
    adr_id: a762d617-9bcc-44cf-88fb-83411c4e4153
    status: accepted
    candidate_group_id: 79bacfaf-fc3f-4593-8ce9-0619a22fbd99
    evidence:
      source: deep
  scope:
    root: crates/ruff_annotate_snippets
    paths:
      - src/**
---

# ruff_annotate_snippets Domain Model Architecture: Domain Message Entities Encapsulate Snippet Content

Scope: applies to `crates/ruff_annotate_snippets/src/**`.

These rules are ALWAYS ACTIVE for:
- Definition of diagnostic snippet domain models, message structures, and display lists within diagnostic rendering modules.
- Renderer formatting components translating diagnostic representations into terminal or text output.

### Rules

- **R-A762D617-001** MUST: Domain message entities MUST encapsulate snippet content through structured Message and DisplayList types, decoupling source annotation inputs from terminal rendering mechanisms.

### Verify

- Discover and run the repository test suite targeting the snippet annotation and rendering domain crate.
- Discover and execute the repository static analysis or linting suite to verify compliance of derived traits and styling contracts.

**Accept when:**

- All unit and integration tests across snippet representation and rendering modules pass without regressions.
- Static analysis checks confirm declarative derive attributes are consistently applied to all domain structures without undocumented manual overrides.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated test suites and linter checks.
- Verified by: Peer code review for changes affecting domain models or public rendering contracts.
- Violation handling: Merge rejection for changes introducing manual trait implementations where standard macro derivation suffices.
- Violation handling: Required refactoring during code review to restore separation between domain data structures and terminal rendering logic.
- Exception process: Explicit architecture review and approval documented in the change request when specialized trait implementations or non-standard styling pipelines are demonstrably necessary.
</enforcement>
