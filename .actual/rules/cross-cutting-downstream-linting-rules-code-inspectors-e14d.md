---
version: 2
name: cross-cutting-downstream-linting-rules-code-inspectors-e14d
description: "ruff_python_index Source Range Indexing and Span Tracing Architecture: Downstream Linting Rules Code Inspectors Not"
metadata:
  actual:
    adr_id: e14d27a6-c810-4e7a-a85a-6ae413d437af
    status: accepted
    candidate_group_id: fb51eb77-2e54-4da5-874c-78669216587a
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_index
    paths:
      - src/**
---

# ruff_python_index Source Range Indexing and Span Tracing Architecture: Downstream Linting Rules Code Inspectors Not

Scope: applies to `crates/ruff_python_index/src/**`.

These rules are ALWAYS ACTIVE for:
- Source position indexing, lexical range lookups, and syntax interval queries within analysis pipelines
- Resolution of nested string intervals and multiline token spans

### Rules

- **R-E14D27A6-001** MUST_NOT: Downstream linting rules and code inspectors MUST_NOT traverse raw token streams or re-parse syntax nodes to determine span intersection when equivalent index queries exist.

### Verify

- Discover and execute the repository unit test suite targeting the indexing crate to validate range lookup assertions.
- Discover and run the project static analysis and linting verification suite to ensure all rules comply with index query contracts.

**Accept when:**

- All unit tests exercising continuation line starts, interpolated string ranges, and multiline containment pass without errors.
- No circular dependencies or direct raw token traverses bypass the indexing contracts in rule implementations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites validating index unit tests and consumer integration passes.
- Verified by: Peer code review verifying that new analysis checks use the Indexer API rather than manual token scanning.
- Violation handling: Code review rejection for implementations introducing ad-hoc token iteration where index queries exist.
- Violation handling: Continuous integration failure on regression of test assertions for range indexing contracts.
- Exception process: Submit an architectural review request detailing why precomputed indexing cannot satisfy the specific performance or access requirement.
</enforcement>
