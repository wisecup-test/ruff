---
version: 2
name: cross-cutting-data-models-representing-external-notebo-7230
description: "ruff_notebook Public Contract and Schema Boundary Architecture: Data Models Representing External Notebook Schemas"
metadata:
  actual:
    adr_id: 72309828-b848-446f-b93f-58ed3f67f45e
    status: accepted
    candidate_group_id: efb3f774-cc3e-4d1d-9543-924ee21d6b04
    evidence:
      source: deep
  scope:
    root: crates/ruff_notebook
    paths:
      - src/**
---

# ruff_notebook Public Contract and Schema Boundary Architecture: Data Models Representing External Notebook Schemas

Scope: applies to `crates/ruff_notebook/src/**`.

These rules are ALWAYS ACTIVE for:
- All modules and components that parse, validate, index, or serialize notebook documents.
- Public interfaces consuming or producing structured notebook cells and text coordinate indices.

### Rules

- **R-72309828-001** MUST: Data models representing external notebook schemas MUST derive standard serialization, deserialization, and equality traits to ensure deterministic round-trip fidelity.

### Verify

- find . -maxdepth 3 -type f -exec grep -l "NotebookIndex" {} +
- find . -maxdepth 3 -type f -exec grep -l "from_raw_notebook" {} +
- find . -maxdepth 3 -type f -exec grep -l "RawNotebook" {} +

**Accept when:**

- Verification discovery locates public contract definitions and all associated unit and round-trip test suites succeed.
- Public interfaces for notebook parsing and coordinate translation maintain bidirectional mapping consistency without regressions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration executing workspace test suites and contract verification passes.
- Verified by: Code review validating adherence to public module boundaries and encapsulation rules.
- Violation handling: Pull requests exposing raw internal structures or circumventing public contract boundaries are blocked from merging.
- Violation handling: Violations discovered in downstream modules require refactoring to use authorized public API methods.
- Exception process: Exceptions require approval from project architecture maintainers documented via architectural review records.
</enforcement>
