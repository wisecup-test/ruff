---
version: 2
name: cross-cutting-iter-fusediterator-trait-custom-iterator-ab08
description: "Adoption of std::iter::FusedIterator Trait for Custom Iterator Implementations: Internal Traversal Iterators Implement Exactsizeiterator Doubleendediterator"
metadata:
  actual:
    adr_id: ab08d7f2-fb81-4e25-bec2-da3deabf45d1
    status: accepted
    candidate_group_id: de230819-187d-43a0-b4e3-6c7901933fe9
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of std::iter::FusedIterator Trait for Custom Iterator Implementations: Internal Traversal Iterators Implement Exactsizeiterator Doubleendediterator

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Custom iterator structs and collections providing sequential item traversal across parsing, linting, and rule registry modules

### Rules

- **R-AB08D7F2-001** SHOULD: Internal traversal iterators SHOULD implement ExactSizeIterator or DoubleEndedIterator alongside std::iter::FusedIterator whenever the underlying collection length or reverse traversal is deterministically bounded.

### Verify

- Discover the repository build script from the project manifest and run the primary test suite targeting custom iterator implementations.
- Locate and execute the static analysis script configured in the repository to verify trait implementation coverage.

**Accept when:**

- All unit tests covering custom iterator state transitions and post-exhaustion next() calls pass successfully.
- The project verification suite completes with zero warnings or errors across all modules defining custom iterators.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites executing iterator exhaustion regression tests
- Verified by: Pull request code reviews validating std::iter::FusedIterator implementation on new custom iterator types
- Violation handling: Merge blockage for pull requests introducing custom iterators without std::iter::FusedIterator
- Violation handling: Creation of remediation tasks to add FusedIterator implementations to non-compliant traversal structs
- Exception process: Submit an architectural exception request detailing why the custom iterator exhibits cyclical or resetting behavior.
- Exception process: Require sign-off from engineering leads prior to merging non-fused iterator structs.
</enforcement>
