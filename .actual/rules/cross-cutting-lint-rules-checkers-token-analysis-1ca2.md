---
version: 2
name: cross-cutting-lint-rules-checkers-token-analysis-1ca2
description: "ruff_notebook CellOffsets Adoption for Notebook Boundary Translation: Lint Rules Checkers Token Analysis Components"
metadata:
  actual:
    adr_id: 1ca2b2d7-fb28-4604-bb84-22b23e8ac606
    status: accepted
    candidate_group_id: d9015052-61a3-4ed3-93fa-6b54764e90fa
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/**
      - src/rules/**
---

# ruff_notebook CellOffsets Adoption for Notebook Boundary Translation: Lint Rules Checkers Token Analysis Components

Scope: applies to `crates/ruff_linter/src/checkers/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Source code checking, rule evaluation, and token analysis operating on notebook documents
- Modules translating diagnostic locations and source spans across cell boundaries

### Rules

- **R-1CA2B2D7-001** MUST: All lint rules, checkers, and token analysis components requiring notebook cell offset calculations MUST use ruff_notebook::CellOffsets to translate positions between notebook cell boundaries and concatenated source locations.

### Verify

- Discover and run the project verification test runner for notebook and rule checker test suites.
- Discover and execute the repository static analysis and linting validation suites across all workspace crates.
- Run the workspace dependency consistency check to verify that all internal crate references resolve to unified local targets.

**Accept when:**

- All automated test suites covering notebook linting, import analysis, and token checking pass without failure.
- Diagnostic locations and code fix ranges in notebook test fixtures match expected cell-relative coordinates.
- No lint checker or rule module implements duplicate cell offset translation logic outside the designated module.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites validating notebook linting scenarios
- Verified by: Architecture and code review of changes touching checker source positioning logic
- Violation handling: Pull requests introducing ad-hoc cell boundary arithmetic will be blocked during review until converted to ruff_notebook::CellOffsets.
- Exception process: Exceptions require documented justification demonstrating why standard cell offset mapping cannot fulfill the performance or structural requirements, approved by the architecture maintainers.
</enforcement>
