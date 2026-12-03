---
version: 2
name: 4505fa38-9fc0-40e7-9bcf-53a1d6eac5e7-adoption-of-ruff-source-file-lineranges-for-source-coordinate-and-line-boundary-resolution-linter-rules-syntax-inspection-components-requiring
description: "Adoption of ruff_source_file::LineRanges for Source Coordinate and Line Boundary Resolution: Linter Rules Syntax Inspection Components Requiring"
metadata:
  actual:
    adr_id: 4505fa38-9fc0-40e7-9bcf-53a1d6eac5e7
    status: accepted
    candidate_group_id: 45435a01-63a2-4296-bb8a-55be29071f82
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/**
      - src/comments/**
      - src/docstrings/**
      - src/rules/**
---

# Adoption of ruff_source_file::LineRanges for Source Coordinate and Line Boundary Resolution: Linter Rules Syntax Inspection Components Requiring

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/checkers/**`
- `src/comments/**`
- `src/docstrings/**`
- `src/rules/**`

## Context

- Linting rules and source transformations across the codebase frequently require line and column coordinates, line boundaries, and indentation metrics to validate syntax.
- Direct string manipulation and repetitive newline searching across individual rule modules introduce performance overhead and risk inconsistent line-offset calculations across different diagnostics.
- A shared source-file abstraction providing line indexing enables rules to query line boundaries uniformly across AST nodes, tokens, and comments.
- Thirty-seven distinct rule modules and comment parsing components adopt the centralized line-range interface to standardize source navigation.

## Problem Statement

Lint rules need to determine exact line ranges and source coordinates when evaluating code constructs, formatting comments, and emitting diagnostic messages. Without a standardized line-range abstraction, individual rule implementations would duplicate newline parsing logic, leading to divergent coordinate calculation behaviors, increased memory allocations, and degraded linting throughput.

## Decision

- **R-4505FA38-001** MUST: All linter rules and syntax inspection components requiring source line coordinates or line-range calculations MUST use ruff_source_file::LineRanges to resolve line boundaries.

## Policy Block

In scope:

- All linter rules inspecting source line boundaries, token spans, indentation, or comment positioning.
- Source-file analysis and comment extraction utilities operating on syntax trees or source buffers.

Out of scope:

- Pure syntax tree checks that operate solely on node structures without referencing source line coordinates.
- Semantic model resolutions that do not emit line-dependent diagnostics or formatting modifications.

## Rationale

- Centralizing line indexing within ruff_source_file::LineRanges ensures single-pass source coordinate computation across thirty-seven rule implementations.
- Uniform adherence to the shared trait prevents discrepancies in line and column reporting between AST checkers and comment processors.
- Reusing precomputed line boundaries eliminates redundant string scanning during rule evaluation passes, maintaining consistent execution performance.

## Consequences

Positive:

- Consistent line and column coordinate resolution across all lint rules and comment handlers.
- Reduced duplication of string searching and newline indexing logic across rule implementations.
- Deterministic source boundary calculations for diagnostic messages and automated code fixes.

Negative:

- Rule implementations take a hard architectural dependency on the shared source-file indexing interface.
- Custom line indexing optimizations for specialized rules must be integrated into the core trait rather than implemented locally.

## Alternatives

- Ad-hoc string scanning and newline counting inside each lint rule (rejected)
  Rejected because: Causes duplicated string traversal logic, increased CPU cycles per rule, and potential calculation discrepancies across diagnostics.
  When valid: Single-file prototype utilities that do not run within the core linting pipeline.
- Storing line and column numbers directly on every AST node during initial parsing (rejected)
  Rejected because: Significantly inflates AST memory footprint and incurs overhead for rules that never query line coordinates.
  When valid: Compilers requiring eager position attribution on all syntax nodes regardless of memory constraints.

## Risks

- Changes to line-range indexing calculations could cause cascading test regressions across dependent lint rules.
  Mitigation: Validate all source coordinate changes against comprehensive rule snapshot tests before merging modifications to core line-range algorithms.
  Owner: engineering team
- Potential performance degradation if line index lookup tables are recomputed rather than shared across rule passes.
  Mitigation: Ensure source file line ranges are computed once per file and referenced immutably across all active inspection passes.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Rule implementations should access LineRanges methods via the locator or checker context rather than instantiating independent line index structures.
- When calculating multi-line spans, query line ranges using AST node text ranges to preserve consistent coordinate offsets.

## Continuation Context

Verify commands:

- echo "Discover and run the project test suite using the configured build tool"
- echo "Discover and run static analysis verification using repository configuration"

Accept when:

- All rule test cases and snapshot validations pass without line range or coordinate calculation errors.
- Static analysis and compilation checks verify that no rule modules invoke unapproved ad-hoc line-splitting routines.

## Enforcement

- Verified by: Continuous integration test workflows verifying rule behavior and snapshot outputs.
- Verified by: Peer code review ensuring new lint rules use the standard LineRanges trait for source coordinates.
- Violation handling: Pull requests introducing manual line calculation or unapproved string splitting will be blocked until refactored to use LineRanges.
- Exception process: Exceptions for specialized source processing routines require explicit review and architectural approval from project maintainers.
