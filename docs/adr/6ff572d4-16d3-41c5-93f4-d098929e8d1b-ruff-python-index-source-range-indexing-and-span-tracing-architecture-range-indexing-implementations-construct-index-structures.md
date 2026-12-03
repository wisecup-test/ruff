---
version: 2
name: 6ff572d4-16d3-41c5-93f4-d098929e8d1b-ruff-python-index-source-range-indexing-and-span-tracing-architecture-range-indexing-implementations-construct-index-structures
description: "ruff_python_index Source Range Indexing and Span Tracing Architecture: Range Indexing Implementations Construct Index Structures"
metadata:
  actual:
    adr_id: 6ff572d4-16d3-41c5-93f4-d098929e8d1b
    status: accepted
    candidate_group_id: fb51eb77-2e54-4da5-874c-78669216587a
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_index
    paths:
      - src/**
---

# ruff_python_index Source Range Indexing and Span Tracing Architecture: Range Indexing Implementations Construct Index Structures

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_index`

Applies to:
- `src/**`

## Context

- Analysis passes and lint rules require fast, frequent spatial lookups against source code spans, including token offsets, continuation lines, comments, and string ranges.
- Computing token boundaries and syntax intervals repeatedly during AST traversals incurs significant runtime penalties and redundant parsing work.
- The codebase introduces ruff_python_index to index token and statement start boundaries into structured range containers during the initial parse pass.
- Standardized range indexing contracts such as intersects, innermost, and outermost enable deterministic spatial relationship checks across nested language constructs.

## Problem Statement

Static analysis and rule verification require frequent inspection of lexical intervals and source position boundaries, such as determining whether an expression falls within an interpolated string or spans multiple lines. Performing linear scans across raw tokens or re-evaluating line offsets on every rule check causes performance bottlenecks and duplicated logic across inspection routines. The system requires a unified, precomputed range indexing architecture that exposes standard interval containment and intersection queries.

## Decision

- **R-6FF572D4-001** MUST: Range indexing implementations MUST construct index structures via from_tokens and capture element start positions using start method queries on tokens and syntax statements.

## Policy Block

In scope:

- Source position indexing, lexical range lookups, and syntax interval queries within analysis pipelines
- Resolution of nested string intervals and multiline token spans

Out of scope:

- Grammar parsing and initial token generation logic
- AST node construction preceding token indexing

## Rationale

- Centralizing range tracking in ruff_python_index decouples lexical interval bookkeeping from semantic rule logic, avoiding redundant linear traversals of tokens.
- Ordered structures such as BTreeMap backing interpolated_string_ranges allow logarithmic resolution of innermost and outermost ranges for nested syntactic elements.
- Exposing standard query interfaces like intersects and contains_range establishes consistent interval predicates across the analysis toolchain.

## Consequences

Positive:

- Reduces redundant source scans by providing precomputed token and line index lookups.
- Provides clear geometric query methods for nested structures such as interpolated strings.
- Improves overall analysis throughput by bounding interval lookup complexity.

Negative:

- Increases memory consumption during parsing to store precomputed range collections.
- Requires index invalidation and reconstruction whenever source content or token streams change.

## Alternatives

- Ad-hoc linear token scanning on demand within individual rules (rejected)
  Rejected because: Incurs quadratic worst-case runtime across multiple inspection passes over large source files
  When valid: Single-pass inspection scripts with minimal queries on small files
- Embedding spatial offset trees directly inside AST nodes (rejected)
  Rejected because: Increases AST node memory representation and tightly couples syntax definitions with layout tracking
  When valid: Compilers requiring mutable AST annotations with minimal separate token analysis

## Risks

- Memory overhead from maintaining multiple indexing structures for large source files.
  Mitigation: Employ compact range structures and lazily compute specialized sub-indices where possible.
  Owner: engineering team
- Off-by-one errors in offset calculations across boundary edge cases such as comments and continuations.
  Mitigation: Enforce comprehensive unit test suites covering boundary conditions and nested constructs.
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
- Construct the primary Indexer instance once per parsed module from the token stream and source text buffer.
- Use interpolated_string_ranges methods innermost and outermost to disambiguate nested formatted expressions without manual boundary math.
- Ensure all range comparisons leverage half-open intervals consistent with the text indexing abstractions.

## Continuation Context

Verify commands:

- Discover and execute the repository unit test suite targeting the indexing crate to validate range lookup assertions.
- Discover and run the project static analysis and linting verification suite to ensure all rules comply with index query contracts.

Accept when:

- All unit tests exercising continuation line starts, interpolated string ranges, and multiline containment pass without errors.
- No circular dependencies or direct raw token traverses bypass the indexing contracts in rule implementations.

## Enforcement

- Verified by: Continuous integration test suites validating index unit tests and consumer integration passes.
- Verified by: Peer code review verifying that new analysis checks use the Indexer API rather than manual token scanning.
- Violation handling: Code review rejection for implementations introducing ad-hoc token iteration where index queries exist.
- Violation handling: Continuous integration failure on regression of test assertions for range indexing contracts.
- Exception process: Submit an architectural review request detailing why precomputed indexing cannot satisfy the specific performance or access requirement.
