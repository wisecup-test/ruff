---
version: 2
name: 7e88650c-f12f-4008-be98-ddde19d803b3-adoption-of-ruff-source-file-lineranges-for-source-line-indexing-consumer-discover-project-dependency-manifest-lock
description: "Adoption of ruff_source_file::LineRanges for Source Line Indexing: Consumer Discover Project Dependency Manifest Lock"
metadata:
  actual:
    adr_id: 7e88650c-f12f-4008-be98-ddde19d803b3
    status: accepted
    candidate_group_id: e16ce1c7-f343-4c8a-896a-2a495b60491d
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/comments/**
      - src/other/**
      - src/statement/**
      - src/string/**
---

# Adoption of ruff_source_file::LineRanges for Source Line Indexing: Consumer Discover Project Dependency Manifest Lock

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/comments/**`
- `src/other/**`
- `src/statement/**`
- `src/string/**`

## Context

- Source code formatting and trivia placement require frequent translation between text offsets, line numbers, and line spans.
- Scattering ad-hoc newline counting across string formatting, comment placement, and syntax clause modules leads to behavioral divergence and performance degradation.
- The internal module ruff_source_file provides the LineRanges trait to standardize line offset calculation across syntax structures.

## Problem Statement

Formatters require precise line and column boundaries to correctly position comments, preserve intentional blank lines, and format complex syntax elements. Performing manual string scans or maintaining divergent line counting implementations causes formatting inconsistencies, platform-dependent newline bugs, and unnecessary performance overhead.

## Decision

- **R-7E88650C-001** MUST: The consumer MUST discover the project dependency manifest and lock artifact to resolve the authoritative version of the source indexing interface before implementation.

## Policy Block

In scope:

- Source formatting passes requiring line count, line break, or line boundary information.
- Comment and trivia placement routines that inspect surrounding whitespace and blank lines.
- String and expression layout modules computing offsets relative to source lines.

Out of scope:

- Pure AST transformations that do not inspect source text layout or trivia positions.
- Serialized output generation that writes formatted tokens without referencing input line offsets.

## Rationale

- Direct imports of ruff_source_file::LineRanges across six distinct formatting modules establish a consistent contract for line index queries.
- Centralizing line range derivation in a shared trait guarantees identical blank-line and trivia boundaries across comment placement and syntax clauses.
- Reusing indexed line range lookups optimizes performance compared to repeated string searches across source text.

## Consequences

Positive:

- Uniform line range lookup semantics across comment placement, string normalization, and clause formatting.
- Eliminates redundant linear scans of source text by querying precomputed or centralized line indexing structures.
- Ensures identical trivia and newline calculation behavior across diverse formatting passes.

Negative:

- Formatting components are coupled to the trait contracts and index representations defined by ruff_source_file.
- Call sites must maintain access to the underlying source or line range provider during formatting traverses.

## Alternatives

- Ad-hoc line splitting and manual newline scanning within each formatting module (rejected)
  Rejected because: Causes duplicate line indexing logic, inconsistent newline handling across platforms, and increased algorithmic complexity in formatting passes.
  When valid: Valid only in isolated one-off scripts with no shared source abstractions.
- Materializing explicit line vectors on every AST node during parsing (rejected)
  Rejected because: Incurs severe memory overhead and allocation penalties across large source inputs.
  When valid: Valid in educational or prototype parsers where memory usage and throughput are unconstrained.

## Risks

- Performance regressions if line range queries perform linear scans on very large source files.
  Mitigation: Ensure the source file abstraction efficiently caches or indexes line offsets to sustain high throughput during formatting passes.
  Owner: engineering team
- Coupling between the formatter and internal source indexing representations could complicate future parser refactorings.
  Mitigation: Maintain strict interface stability for LineRanges and isolate internal line-table representation changes within ruff_source_file.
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
- Implementers must import ruff_source_file::LineRanges whenever calculating line boundaries, empty line counts, or trivia placement offsets.
- Line boundary operations should leverage the trait methods directly on the source abstraction rather than copying source slices into local buffers.

## Continuation Context

Verify commands:

- Discover the project build and test orchestration configuration and execute the unit and integration test suite.
- Run the project static analysis and linting verification suite to check for unauthorized line-scanning patterns.

Accept when:

- All source line boundary and line range queries in formatting passes execute through ruff_source_file::LineRanges without ad-hoc line counting.
- Verification suite passes with zero regressions in formatting, trivia placement, and line range resolution.
- Module imports and trait bounds adhere strictly to the shared source file indexing interface.

## Enforcement

- Verified by: Automated static analysis checks verifying absence of raw newline counting loops in formatting passes.
- Verified by: Automated verification test suites validating line boundary handling and comment positioning.
- Verified by: Peer code reviews on all changes touching formatting and trivia placement modules.
- Violation handling: Code containing ad-hoc newline scanning or bypassing ruff_source_file::LineRanges is rejected in automated verification.
- Violation handling: Violations must be refactored to consume the LineRanges trait before acceptance.
- Exception process: Exceptions require architecture review demonstrating why ruff_source_file::LineRanges cannot fulfill the indexing requirement.
- Exception process: Approved exceptions must document boundary isolation and an eventual unification plan.
