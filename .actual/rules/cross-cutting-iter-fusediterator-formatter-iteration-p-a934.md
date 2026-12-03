---
version: 2
name: cross-cutting-iter-fusediterator-formatter-iteration-p-a934
description: "Adoption of std::iter::FusedIterator for Formatter Iteration Pipelines: Downstream Iterator Adapters Consumers That Require"
metadata:
  actual:
    adr_id: a9342b55-eac6-418b-af36-2dd18e0a5299
    status: accepted
    candidate_group_id: 9e707935-68fa-44ec-84e3-7116a0b87d89
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Adoption of std::iter::FusedIterator for Formatter Iteration Pipelines: Downstream Iterator Adapters Consumers That Require

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Custom iterator implementations within formatting modules, token traversal utilities, and AST stream processing components.
- Iterator adapters constructed for comment mapping, verbatim token tracking, and lexical normalization.

### Rules

- **R-A9342B55-001** SHOULD: Downstream iterator adapters and consumers that require lookahead SHOULD constrain generic iterator parameters with the std::iter::FusedIterator bound.

### Verify

- Discover and run the project test suite targeting formatting modules to verify iterator behavior and post-exhaustion invariants.
- Discover and execute the project static analysis and linting scripts to verify trait conformance across all custom iterator types.

**Accept when:**

- All discovered test suites execute successfully with zero failures.
- Unit tests for custom iterators demonstrate that subsequent calls to next after initial exhaustion return None.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration workflows executing the project test suites and linter suites.
- Verified by: Peer code review verifying that any new custom Iterator implementation includes the corresponding FusedIterator implementation.
- Violation handling: Merge requests introducing custom iterators that omit std::iter::FusedIterator are blocked during code review until the trait is implemented and tested.
- Exception process: Exceptions must be documented with an architectural justification in code comments explaining why an iterator is inherently non-fusible and approved by a maintainer.
</enforcement>
