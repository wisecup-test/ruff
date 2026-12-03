---
version: 2
name: cross-cutting-indexer-core-module-consumers-expose-4ce0
description: "Adoption of indexer::Indexer Core Module: Consumers Expose Convenience Accessor Methods Indexer"
metadata:
  actual:
    adr_id: 4ce01281-3529-4327-ab6d-6babe9fe6843
    status: accepted
    candidate_group_id: 0ff6b980-6c13-4f78-9f1f-83dbaf4dce57
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_index
    paths:
      - src/**
---

# Adoption of indexer::Indexer Core Module: Consumers Expose Convenience Accessor Methods Indexer

Scope: applies to `crates/ruff_python_index/src/**`.

These rules are ALWAYS ACTIVE for:
- Modules performing source text indexing, line offset resolution, or lexical token mapping.
- Internal libraries coordinating syntax navigation and source position translation.

### Rules

- **R-4CE01281-001** MAY: Consumers MAY expose convenience accessor methods on the indexer::Indexer interface for specialized boundary queries required by downstream syntax visitors.

### Verify

- Discover and run the project test runner to execute the test suite covering the indexing module.
- Discover and invoke the project static analysis suite to verify type correctness and boundary enforcement across indexer consumers.

**Accept when:**

- All test suites exercising indexer::Indexer offset calculations pass without regressions.
- Static analysis confirms all source position lookups route through the indexer::Indexer interface without ad-hoc indexing logic.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated pipeline checks executing unit and integration test suites on proposed changes.
- Verified by: Peer review verifying adherence to the indexer::Indexer interface boundaries.
- Violation handling: Code introducing independent or ad-hoc source indexing logic will be blocked in code review.
- Violation handling: Violating pull requests must refactor source position calculations into the indexer::Indexer component.
- Exception process: Exceptions require review and approval from architectural module maintainers.
- Exception process: Approved exceptions must document the rationale for bypassing centralized indexing in a dedicated tracking issue.
</enforcement>
