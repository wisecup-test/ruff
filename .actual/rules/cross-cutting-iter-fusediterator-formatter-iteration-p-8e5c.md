---
version: 2
name: cross-cutting-iter-fusediterator-formatter-iteration-p-8e5c
description: "Adoption of std::iter::FusedIterator for Formatter Iteration Pipelines: Before Declaring Introducing Dependencies External Utility"
metadata:
  actual:
    adr_id: 8e5c327c-4827-4124-b8a1-cfa7499fb4fd
    status: accepted
    candidate_group_id: 9e707935-68fa-44ec-84e3-7116a0b87d89
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Adoption of std::iter::FusedIterator for Formatter Iteration Pipelines: Before Declaring Introducing Dependencies External Utility

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Custom iterator implementations within formatting modules, token traversal utilities, and AST stream processing components.
- Iterator adapters constructed for comment mapping, verbatim token tracking, and lexical normalization.

### Rules

- **R-8E5C327C-001** MUST: Before declaring or introducing dependencies on external utility crates or versioned libraries, the consumer MUST inspect the project dependency manifest and authoritative lock artifact to resolve and verify the exact declared version.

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
