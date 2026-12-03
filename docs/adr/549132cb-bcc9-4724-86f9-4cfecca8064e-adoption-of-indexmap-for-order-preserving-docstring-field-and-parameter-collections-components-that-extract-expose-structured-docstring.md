---
version: 2
name: 549132cb-bcc9-4724-86f9-4cfecca8064e-adoption-of-indexmap-for-order-preserving-docstring-field-and-parameter-collections-components-that-extract-expose-structured-docstring
description: "Adoption of IndexMap for Order-Preserving Docstring Field and Parameter Collections: Components That Extract Expose Structured Docstring"
metadata:
  actual:
    adr_id: 549132cb-bcc9-4724-86f9-4cfecca8064e
    status: accepted
    candidate_group_id: b2e89589-865e-4790-834c-f43f2c1a80b2
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of IndexMap for Order-Preserving Docstring Field and Parameter Collections: Components That Extract Expose Structured Docstring

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_ide`

Applies to:
- `src/**`

## Context

- Docstring parsing and IDE document presentation modules extract and structure function parameters, return fields, and metadata directives.
- Standard hash collections do not preserve insertion order, introducing non-deterministic output in documentation rendering and automated snapshot tests.
- Sorted associative collections reorder parameters lexicographically, altering the author's logical parameter flow.
- Components require constant-time key lookup by parameter name alongside strict preservation of source declaration order.

## Problem Statement

Extracting parameter and field documentation from docstrings requires both efficient keyed lookup by parameter name and strict preservation of declaration order for user presentation and deterministic snapshot testing. Standard unordered collections yield non-deterministic ordering that disrupts user-facing documentation and breaks test fixtures, whereas linear sequences impose lookup performance penalties during repeated parameter lookups.

## Decision

- **R-549132CB-001** MUST: Components that extract and expose structured docstring metadata MUST use IndexMap to store parameter and field collections, preserving declaration ordering while enabling keyed access.

## Policy Block

In scope:

- Docstring parsing and AST inspection components that extract function, method, or class parameters and fields.
- Structured documentation rendering pipelines generating user-facing hover documentation, signature hints, or text extracts.
- Snapshot test suites asserting deterministic ordering of documentation collections.

Out of scope:

- Internal symbol caches and lookup tables where iteration order is irrelevant to output or presentation.
- Collections requiring frequent middle-sequence insertions or deletions where ordered map mechanics introduce unnecessary overhead.

## Rationale

- IndexMap preserves insertion order while offering average constant-time key lookup, satisfying the twin requirements of order preservation and fast access.
- Deterministic collection ordering ensures automated snapshot tests remain reliable across different execution environments and platforms.
- Preserving author-defined parameter sequence accurately conveys semantic significance in IDE tooltips and signature help.

## Consequences

Positive:

- Guarantees deterministic presentation order matching source code declaration across all IDE hover and signature documentation.
- Enables stable snapshot testing without requiring custom sorting or post-processing filter hooks.
- Maintains fast constant-time lookup by parameter name during validation and type-merging passes.

Negative:

- Slightly higher memory overhead per entry compared to a minimal vector of tuples for small collections.
- Introduces an external collection dependency into the core docstring processing subsystem.

## Alternatives

- Standard Unordered Hash Map (rejected)
  Rejected because: Arbitrary iteration ordering produces non-deterministic documentation rendering, disrupts parameter sequences shown to developers in IDE tooltips, and causes snapshot test instability.
  When valid: When collections are accessed solely by key and never iterated for presentation, serialization, or snapshot testing.
- Ordered Associative Tree Map (rejected)
  Rejected because: Sorts keys lexicographically rather than preserving author-defined source declaration order, misrepresenting the logical flow of parameters.
  When valid: When collection keys must be presented in sorted alphabetical order regardless of source appearance.
- Linear Vector of Key-Value Pairs (rejected)
  Rejected because: Requires linear search for key lookups, increasing lookup latency during frequent parameter queries and duplicate detection.
  When valid: When collection cardinality is guaranteed to be extremely small and keyed lookups are never performed.

## Risks

- Slight memory overhead relative to minimal contiguous vectors for very small parameter collections.
  Mitigation: Profile memory utilization during docstring parsing passes to confirm memory overhead remains negligible for typical documentation sizes.
  Owner: Language Tooling Team
- Accidental loss of ordering guarantees if intermediate transformation layers convert collections into unordered hash structures.
  Mitigation: Maintain IndexMap across all intermediate extraction boundaries and validate rendering order via continuous integration snapshot suites.
  Owner: Language Tooling Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Populate IndexMap entries sequentially as parameters and fields are encountered during docstring parsing to preserve source order.
- Preserve the underlying IndexMap structure throughout rendering and intermediate transformations without converting to unordered maps.

## Continuation Context

Verify commands:

- Discover the project workspace test runner and execute the test suite covering docstring parsing and rendering to verify snapshot stability and parameter ordering.
- Discover the repository linter and static analysis configuration to verify that docstring metadata structures adhere to architectural ordering rules.

Accept when:

- All unit and snapshot test suites covering docstring parsing, extraction, and rendering pass with deterministic output matching baseline snapshots.
- Parameter documentation extracted from docstrings preserves the exact declaration sequence in rendered documentation structures.
- Static analysis confirms all public and internal docstring parameter extraction signatures use IndexMap rather than unordered map types.

## Enforcement

- Verified by: Automated snapshot test suites executed in continuous integration verifying deterministic docstring output.
- Verified by: Static analysis and code review checks verifying that docstring extraction APIs return IndexMap instead of unordered maps.
- Violation handling: Code introducing unordered collections for ordered docstring presentation will be rejected during automated testing or code review.
- Exception process: Exceptions require written architectural justification and approval from the language tooling maintainers, supported by performance profiling demonstrating that ordering is unnecessary.
