---
version: 2
name: cross-cutting-external-consumers-interact-notebook-str-b265
description: "ruff_notebook Public Contract and Schema Boundary Architecture: External Consumers Interact Notebook Structures Exclusively"
metadata:
  actual:
    adr_id: b265cafa-6786-47c1-a93f-ff1ab2396ba0
    status: accepted
    candidate_group_id: efb3f774-cc3e-4d1d-9543-924ee21d6b04
    evidence:
      source: deep
  scope:
    root: crates/ruff_notebook
    paths:
      - src/**
---

# ruff_notebook Public Contract and Schema Boundary Architecture: External Consumers Interact Notebook Structures Exclusively

Scope: applies to `crates/ruff_notebook/src/**`.

These rules are ALWAYS ACTIVE for:
- All modules and components that parse, validate, index, or serialize notebook documents.
- Public interfaces consuming or producing structured notebook cells and text coordinate indices.

### Rules

- **R-B265CAFA-001** MUST: External consumers MUST interact with notebook structures exclusively through the designated public contracts of the ruff_notebook module rather than parsing raw document structures directly.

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
