---
version: 2
name: cross-cutting-engineers-not-compare-hash-anynoderef-b52c
description: "NodeRefEqualityKey Module for Identity-Based AST Comment Mapping: Engineers Not Compare Hash Anynoderef Instances"
metadata:
  actual:
    adr_id: b52c9213-dcbb-49c9-808f-a1238a58e2aa
    status: accepted
    candidate_group_id: cc2a907c-e45e-4876-b363-5fb490184f6f
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/comments/**
---

# NodeRefEqualityKey Module for Identity-Based AST Comment Mapping: Engineers Not Compare Hash Anynoderef Instances

Scope: applies to `crates/ruff_python_formatter/src/comments/**`.

These rules are ALWAYS ACTIVE for:
- AST comment attachment, comment placement visitors, and trivia formatting passes that associate comments with syntax nodes.
- Any map or lookup table indexing AST nodes by identity during code formatting.

### Rules

- **R-B52C9213-001** MUST_NOT: Engineers MUST_NOT compare or hash AnyNodeRef instances directly by structural value within comment placement maps.

### Verify

- Discover and execute the repository unit test suite targeting the comment key and formatting modules.
- Discover and execute the repository snapshot tests to verify comment placement formatting stability.
- Discover and run the project code quality and lint checks across the formatting crate.

**Accept when:**

- All unit tests verifying reference equality and inequality for syntax node keys pass without failure.
- All snapshot tests verifying comment placement and formatting output match expected baselines.
- Static type analysis and borrow checker validations pass without lifetime or reference errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites executing unit and snapshot tests.
- Verified by: Automated code formatting and linter checks in the verification pipeline.
- Verified by: Peer code review for changes involving comment placement and AST mapping.
- Violation handling: Pull requests introducing direct structural comparisons in comment maps will be blocked by automated test regressions or reviewer rejection.
- Violation handling: Code changes causing comment key collisions will fail snapshot testing in continuous integration.
- Exception process: Submit an architectural review request to the module maintainers outlining why structural or integer-based indexing is required.
- Exception process: Obtain sign-off from a core formatting maintainer and provide comprehensive snapshot test coverage for the alternative scheme.
</enforcement>
