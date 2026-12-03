---
version: 2
name: c964352b-6751-4d02-afe5-a8e783479478-adoption-of-ruff-python-trivia-for-ast-trivia-and-range-analysis-formatting-routines-requiring-syntax-trivia-parenthesization
description: "Adoption of ruff_python_trivia for AST Trivia and Range Analysis: Formatting Routines Requiring Syntax Trivia Parenthesization"
metadata:
  actual:
    adr_id: c964352b-6751-4d02-afe5-a8e783479478
    status: accepted
    candidate_group_id: a5facd11-d03d-4630-99b0-ceac74b32709
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Adoption of ruff_python_trivia for AST Trivia and Range Analysis: Formatting Routines Requiring Syntax Trivia Parenthesization

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/**`

## Context

- Syntax tree formatting requires precise identification of non-semantic source elements such as parentheses, comments, and whitespace spans without mutating core AST representations.
- Ad hoc inspection of raw source tokens within separate formatting modules risks inconsistent formatting behavior and duplicated scanning overhead.
- Standardizing on a dedicated trivia extraction and range analysis module decouples layout trivia concerns from abstract syntax tree definitions.

## Problem Statement

Code formatting engines require reliable access to non-semantic source elements such as parentheses, comments, and whitespace spans, but embedding layout trivia directly into core abstract syntax tree nodes bloats data structures, while ad hoc token scanning introduces inconsistency and performance degradation across formatting passes.

## Decision

- **R-C964352B-001** MUST: Formatting routines requiring syntax trivia or parenthesization analysis MUST use ruff_python_trivia::TriviaRanges to extract and inspect trivia ranges from parsed tokens rather than manually scanning raw source slices.

## Policy Block

In scope:

- Syntax formatting passes and expression layout logic requiring trivia or parenthesization inspection.
- Range querying workflows that correlate AST node boundaries with surrounding source trivia.

Out of scope:

- Compiler components operating exclusively on high-level semantic graphs where source text positions and trivia are absent.
- External serialization workflows where concrete syntax trivia has already been discarded.

## Rationale

- Centralizing trivia handling in ruff_python_trivia::TriviaRanges keeps the core AST data structures clean and avoids redundant memory overhead in compiler phases that do not require layout metadata.
- Implementing the Ranged trait across syntax elements provides a unified mechanism to resolve source text spans against precomputed trivia ranges.
- Extracting trivia ranges once from token streams ensures deterministic comment and parenthesization queries across all downstream formatting operations.

## Consequences

Positive:

- Enforces consistent and deterministic handling of non-semantic syntactic trivia such as comments, whitespace, and parentheses across all expressions.
- Keeps core AST data representations clean and decoupled from ephemeral formatting concerns.
- Enables reuse of precomputed trivia ranges between expression formatters and comment positioning passes.

Negative:

- Formatting modules incur an architectural dependency on the dedicated trivia analysis module and its internal representation.
- Retaining precomputed trivia collections alongside the AST increases overall memory utilization during active formatting passes.

## Alternatives

- Embed trivia and parenthesization metadata directly within core AST node types (rejected)
  Rejected because: Pollutes the central AST data structures with layout-specific metadata, increasing memory overhead for compiler passes that do not require trivia.
  When valid: Valid only in single-pass compilers where AST nodes are discarded immediately following code generation.
- Perform ad hoc string slicing and token re-scanning at the point of each formatting decision (rejected)
  Rejected because: Introduces duplicated, inconsistent scanning logic and degrades throughput across formatting operations.
  When valid: Valid only in lightweight text-replacement utilities lacking a structured syntax tree representation.

## Risks

- Drift between parser token definitions and trivia range collection logic leading to incorrect parenthesized range identification.
  Mitigation: Validate trivia extraction against comprehensive test suites covering nested, multiline, and trailing-comment parenthesized expressions.
  Owner: engineering team
- Excessive memory consumption when caching trivia ranges for large source modules.
  Mitigation: Maintain trivia collections as compact range vectors and share them immutably within the formatting context.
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
- Pass immutable references to precomputed trivia ranges into the formatting context rather than instantiating redundant collections per node.
- Coordinate node span lookups with trivia boundaries using the shared range abstraction interface.

## Continuation Context

Verify commands:

- Discover the repository build tool from the project manifest and run all unit test suites targeting trivia range extraction.
- Discover and execute the project test runner to validate parenthesized expression handling across formatting test fixtures.

Accept when:

- All automated tests verifying trivia range detection and parenthesized expression boundaries pass successfully.
- Syntax formatting pipelines accurately resolve trivia ranges across all test suites without re-scanning raw source text.

## Enforcement

- Verified by: Continuous integration test suites executed against proposed changes.
- Verified by: Peer code review validating that layout decisions consume trivia queries via shared context structures.
- Violation handling: Pull requests introducing ad hoc trivia tokenization or raw source slicing in formatting logic will be rejected pending refactoring.
- Exception process: Exceptions require approval from architectural maintainers following documented technical justification detailing why standard trivia range collections are insufficient.
