---
version: 2
name: cross-cutting-components-not-use-unordered-hash-589a
description: "Adoption of IndexMap for Order-Preserving Docstring Field and Parameter Collections: Components Not Use Unordered Hash Map"
metadata:
  actual:
    adr_id: 589af163-6b9b-4d09-bc2a-55dd7967048b
    status: accepted
    candidate_group_id: b2e89589-865e-4790-834c-f43f2c1a80b2
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of IndexMap for Order-Preserving Docstring Field and Parameter Collections: Components Not Use Unordered Hash Map

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- Docstring parsing and AST inspection components that extract function, method, or class parameters and fields.
- Structured documentation rendering pipelines generating user-facing hover documentation, signature hints, or text extracts.
- Snapshot test suites asserting deterministic ordering of documentation collections.

### Rules

- **R-589AF163-001** MUST_NOT: Components MUST NOT use unordered hash map collections for docstring parameters when iteration order affects documentation presentation or snapshot testing.

### Verify

- Discover the project workspace test runner and execute the test suite covering docstring parsing and rendering to verify snapshot stability and parameter ordering.
- Discover the repository linter and static analysis configuration to verify that docstring metadata structures adhere to architectural ordering rules.

**Accept when:**

- All unit and snapshot test suites covering docstring parsing, extraction, and rendering pass with deterministic output matching baseline snapshots.
- Parameter documentation extracted from docstrings preserves the exact declaration sequence in rendered documentation structures.
- Static analysis confirms all public and internal docstring parameter extraction signatures use IndexMap rather than unordered map types.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated snapshot test suites executed in continuous integration verifying deterministic docstring output.
- Verified by: Static analysis and code review checks verifying that docstring extraction APIs return IndexMap instead of unordered maps.
- Violation handling: Code introducing unordered collections for ordered docstring presentation will be rejected during automated testing or code review.
- Exception process: Exceptions require written architectural justification and approval from the language tooling maintainers, supported by performance profiling demonstrating that ordering is unnecessary.
</enforcement>
