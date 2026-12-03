---
version: 2
name: cross-cutting-public-diagnostic-error-structures-imple-3cc4
description: "ruff_python_parser Public API Contract Architecture: Public Diagnostic Error Structures Implement Location"
metadata:
  actual:
    adr_id: 3cc43952-16b6-44e2-8037-bdf5202d218a
    status: accepted
    candidate_group_id: c92c31db-bc97-45ff-ae1a-6e87ec657fa1
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# ruff_python_parser Public API Contract Architecture: Public Diagnostic Error Structures Implement Location

Scope: applies to `crates/ruff_python_parser/src/**`.

These rules are ALWAYS ACTIVE for:
- All public-facing modules, functions, and data structures exposed by the ruff_python_parser crate to external consumers and workspace crates.
- Public contracts governing configuration options, error models, AST visitor interfaces, and token streaming abstractions.

### Rules

- **R-3CC43952-001** MUST: Public diagnostic and error structures MUST implement into_error and location contract interfaces to expose structured error payloads and source text offsets without exposing raw internal parser token streams.

### Verify

- Discover and run the project workspace test command identified from the root repository manifest to execute all public API integration tests.
- Execute the repository unit test suite targeting parser public contracts and snapshot test suites to ensure lexical and syntactic compatibility.

**Accept when:**

- All public parsing facade tests pass across default and custom configuration options.
- Compile-time static assertions for public error and token memory sizes evaluate without failure across supported targets.
- Public API contract surface tests confirm that internal parser state machines remain unexported.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks running repository test suites and public API documentation checks.
- Verified by: Mandatory architecture and code review for any pull request modifying public function signatures or options structures.
- Violation handling: Pull requests introducing breaking changes to public parsing functions without option backward compatibility are blocked by automated review gates.
- Violation handling: Unapproved public exports of internal parser components must be reverted before merging.
- Exception process: Submit an architectural review request to the compiler frontend team detailing the rationale for non-standard public API exposure.
</enforcement>
