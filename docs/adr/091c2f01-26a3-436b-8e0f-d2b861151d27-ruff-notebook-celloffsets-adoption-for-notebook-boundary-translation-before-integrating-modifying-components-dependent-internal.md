---
version: 2
name: 091c2f01-26a3-436b-8e0f-d2b861151d27-ruff-notebook-celloffsets-adoption-for-notebook-boundary-translation-before-integrating-modifying-components-dependent-internal
description: "ruff_notebook CellOffsets Adoption for Notebook Boundary Translation: Before Integrating Modifying Components Dependent Internal"
metadata:
  actual:
    adr_id: 091c2f01-26a3-436b-8e0f-d2b861151d27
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

# ruff_notebook CellOffsets Adoption for Notebook Boundary Translation: Before Integrating Modifying Components Dependent Internal

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/checkers/**`
- `src/rules/**`

## Context

- Notebook documents require translating global source code offsets to cell-relative offsets to emit accurate diagnostic locations for individual cells.
- The workspace module ruff_notebook provides the CellOffsets type to encapsulate cell boundaries and position translations.
- Core inspection engines, including AST checking, token analysis, and rule helper modules, require a standard method to resolve notebook cell positions without reimplementing offset math.
- The module is adopted across multiple rule and checker implementations to standardize notebook source index translation across the codebase.

## Problem Statement

When analyzing Jupyter notebook sources, linters process concatenated or unified source representations, yet user-facing diagnostics, auto-fixes, and source location references must be mapped back to individual cell offsets. Without a standardized cell boundary abstraction, individual rule implementations and checker routines would either reimplement custom boundary offset logic or fail to support notebook workflows accurately.

## Decision

- **R-091C2F01-001** MUST: Before integrating or modifying components dependent on internal or external dependencies, the engineering team MUST discover the repository dependency manifest and lock artifact to inspect and verify the exact resolved version.

## Policy Block

In scope:

- Source code checking, rule evaluation, and token analysis operating on notebook documents
- Modules translating diagnostic locations and source spans across cell boundaries

Out of scope:

- Stand-alone flat source file checking where notebook cell boundaries do not exist
- Lower-level parsing pipelines operating strictly on isolated single-cell inputs prior to concatenation

## Rationale

- Centralizing notebook cell offset translation in ruff_notebook::CellOffsets ensures uniform diagnostic coordinates across all checker and rule modules.
- Reusing an established workspace data structure prevents duplication of error-prone index calculations across disparate lint rules.
- Evidence demonstrates multi-module convergence where token checkers, import visitors, and rule implementations rely on the identical cell offset interface.

## Consequences

Positive:

- Uniform diagnostic and range reporting across notebook cells in all supported rule suites.
- Elimination of redundant, error-prone offset conversion logic across checkers and helpers.
- Decoupled notebook cell boundary representation from underlying parser and visitor implementations.

Negative:

- Creates an internal dependency coupling between core lint checkers and the notebook module.
- Requires rule authors to account for notebook cell offset context when handling source positions.

## Alternatives

- Ad-hoc cell offset calculation within individual lint checkers and rules (rejected)
  Rejected because: Duplicating offset math introduces calculation discrepancies and increases maintenance overhead across rules.
  When valid: Only viable in self-contained prototype scripts with no shared rule infrastructure.
- Embedding notebook cell coordinates directly inside AST node metadata during initial parsing (rejected)
  Rejected because: Bloats the AST memory footprint for non-notebook files and mixes file container concerns into the core syntax tree.
  When valid: Viable in parsers dedicated exclusively to notebook environments without standard file support.

## Risks

- Performance overhead if cell offset lookups are performed redundantly inside tight token scanning loops
  Mitigation: Utilize efficient binary search or indexed lookups within the cell offsets data structure and cache lookup contexts across visitor traversals
  Owner: Linter Core Team
- Breaking API changes in the internal notebook module affecting multiple downstream checkers
  Mitigation: Maintain strict internal module API boundaries and run comprehensive automated integration test suites across all checker categories
  Owner: Linter Core Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When authoring or modifying rules that calculate source positions, verify whether the enclosing checker provides notebook cell offset context before computing diagnostic spans.
- Ensure that position translation through ruff_notebook::CellOffsets is invoked consistently when emitting diagnostic locations and fix text edits.

## Continuation Context

Verify commands:

- Discover and run the project verification test runner for notebook and rule checker test suites.
- Discover and execute the repository static analysis and linting validation suites across all workspace crates.
- Run the workspace dependency consistency check to verify that all internal crate references resolve to unified local targets.

Accept when:

- All automated test suites covering notebook linting, import analysis, and token checking pass without failure.
- Diagnostic locations and code fix ranges in notebook test fixtures match expected cell-relative coordinates.
- No lint checker or rule module implements duplicate cell offset translation logic outside the designated module.

## Enforcement

- Verified by: Automated continuous integration test suites validating notebook linting scenarios
- Verified by: Architecture and code review of changes touching checker source positioning logic
- Violation handling: Pull requests introducing ad-hoc cell boundary arithmetic will be blocked during review until converted to ruff_notebook::CellOffsets.
- Exception process: Exceptions require documented justification demonstrating why standard cell offset mapping cannot fulfill the performance or structural requirements, approved by the architecture maintainers.
