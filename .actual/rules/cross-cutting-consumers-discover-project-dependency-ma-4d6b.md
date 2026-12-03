---
version: 2
name: cross-cutting-consumers-discover-project-dependency-ma-4d6b
description: "ruff_python_index Indexer Adoption: Consumers Discover Project Dependency Manifest Inspect"
metadata:
  actual:
    adr_id: 4d6b1cbd-a3b9-470a-b464-7669ab6534c6
    status: accepted
    candidate_group_id: f6ae4495-eb0d-4af9-b8d0-969fc57b37b7
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# ruff_python_index Indexer Adoption: Consumers Discover Project Dependency Manifest Inspect

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Linter checkers analyzing physical lines, logical lines, and import statements
- Lint rule implementations inspecting comment ranges, trivia boundaries, or token positions
- Directive extraction logic locating suppression comments and sorting directives

### Rules

- **R-4D6B1CBD-001** MUST: Consumers MUST discover the project dependency manifest and inspect the repository lock or resolution artifact to determine exact dependency resolution before implementing indexing logic.

### Verify

- Discover the project build and test runner from the repository manifest and execute all unit and integration test suites.
- Discover the linter and compiler verification commands from the project configuration and execute them across the workspace.

**Accept when:**

- All lint rule checks and directive extractors compile and pass automated test suites using Indexer queries.
- No lint rules or checker routines perform redundant raw token scans when an Indexer reference is available.
- Verification scripts discovered from the project manifest execute without errors or warnings.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites discovered from the repository manifest.
- Verified by: Peer code review during pull request inspection.
- Violation handling: Pull requests introducing redundant token iteration in rules where an Indexer is available will be blocked.
- Violation handling: Violations detected during code review must be refactored to consume the standard Indexer API.
- Exception process: Exceptions require architectural review and justification demonstrating why an isolated rule cannot consume the Indexer abstraction.
- Exception process: Approved exceptions must be tracked in issue tracking systems and scoped to specific modules.
</enforcement>
