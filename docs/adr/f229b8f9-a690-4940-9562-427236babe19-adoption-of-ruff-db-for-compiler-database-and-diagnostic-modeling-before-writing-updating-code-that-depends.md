---
version: 2
name: f229b8f9-a690-4940-9562-427236babe19-adoption-of-ruff-db-for-compiler-database-and-diagnostic-modeling-before-writing-updating-code-that-depends
description: "Adoption of ruff_db for Compiler Database and Diagnostic Modeling: Before Writing Updating Code That Depends"
metadata:
  actual:
    adr_id: f229b8f9-a690-4940-9562-427236babe19
    status: accepted
    candidate_group_id: df8da845-f7c1-4c13-b59b-5d5b92d96a2f
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of ruff_db for Compiler Database and Diagnostic Modeling: Before Writing Updating Code That Depends

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_ide`

Applies to:
- `src/**`

## Context

- IDE language services require low-latency, incremental access to source text, parsed syntax trees, and semantic symbols across multiple files without incurring redundant filesystem input/output or reparsing costs.
- Maintaining independent data schemas for compiler diagnostics and IDE protocol annotations creates translation overhead and inconsistent diagnostic presentation across analysis tooling.
- Adopting a centralized database abstraction layer establishes unified file identity handling, memoized syntax querying, and standardized diagnostic data structures across all IDE language features.

## Problem Statement

IDE language features such as workspace symbol searching and folding range calculation require efficient, incremental access to file contents and parse trees, as well as a consistent mechanism for reporting diagnostics and annotated source spans. Without a unified compiler database foundation, disparate language server services risk introducing fragmented file handling, duplicate parsing passes, and incompatible diagnostic representations.

## Decision

- **R-F229B8F9-001** MUST: Before writing or updating code that depends on ruff_db, engineers MUST inspect the project lock artifact to resolve the authoritative locked dependency version and verify API compatibility against that exact version documentation.

## Policy Block

In scope:

- Implementation of IDE language services, syntax analysis features, and diagnostic rendering within the language analysis engine.
- Querying file contents, parsed abstract syntax trees, and source code spans for language server capabilities.

Out of scope:

- Standalone utility modules that operate strictly on primitive data types without compiler or file context.
- External protocol transport adapters that do not directly interact with semantic source analysis or diagnostic formatting.

## Rationale

- Grounding IDE features in ruff_db ensures that file identity, source text retrieval, and module parsing benefit from query caching and memoization, which are critical for low-latency interactive responsiveness.
- Standardizing on ruff_db diagnostic types eliminates schema conversion friction between compiler linting passes and IDE feedback mechanisms, allowing seamless transformation into language server diagnostics.
- Utilizing ruff_db File handles provides uniform file abstraction across diverse virtual and physical filesystems without leaking operating system path concerns into core analysis logic.

## Consequences

Positive:

- Consistent file identity and source text resolution across all IDE language features.
- Reduced latency through incremental computation and query caching for parsed module representations.
- Uniform diagnostic and span annotations across both batch analysis and interactive editor workflows.

Negative:

- Coupling of IDE service modules to compiler database query lifecycles and data representations.
- Slightly increased test setup complexity requiring database initialization and cursor test harness structures.

## Alternatives

- Direct filesystem reading and localized ad-hoc parsing per IDE feature (rejected)
  Rejected because: Bypassing the central database leads to redundant parsing overhead, inconsistent file caching, and higher latency during interactive editor operations.
  When valid: Valid only in standalone single-file command-line utilities operating outside language server environments.
- Custom decoupled diagnostic schemas independent of compiler database types (rejected)
  Rejected because: Maintaining disparate diagnostic data structures introduces unnecessary translation layers and maintenance overhead between compiler analysis and editor presentation.
  When valid: Valid when designing an external protocol adapter layer completely isolated from compiler internals.

## Risks

- Changes to ruff_db database queries or diagnostic struct definitions may cascade into multiple IDE feature implementations.
  Mitigation: Encapsulate feature-specific query logic behind stable public contracts and validate changes using snapshot test harnesses across all language features.
  Owner: Language Tooling Team
- Suboptimal query invalidation or memory retention if database references are retained longer than necessary.
  Mitigation: Scope database transactions strictly to the duration of the request and rely on database-managed file references rather than persistent heap allocations.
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
- When constructing tests for IDE capabilities, utilize the cursor test builder infrastructure and snapshot assertion utilities to verify diagnostic spans and symbol metadata against expected reference states.
- Ensure that diagnostic annotations map precisely to source text spans provided by the database file abstractions to prevent out-of-bounds offset slicing.

## Continuation Context

Verify commands:

- test_runner=$(find . -maxdepth 2 -type f \( -name "*test*" -o -name "*check*" -o -name "*build*" \) | head -n 1) && [ -n "$test_runner" ] && echo "Discovered project build and test configuration"
- manifest=$(find . -maxdepth 2 -type f \( -name "*manifest*" -o -name "*toml" -o -name "*json" \) | head -n 1) && [ -n "$manifest" ] && echo "Verified presence of dependency declarations"

Accept when:

- All IDE feature test suites execute and pass without diagnostic span or symbol query regressions.
- Snapshot assertions for workspace symbols and folding ranges match approved reference outputs.

## Enforcement

- Verified by: Automated continuous integration test suites validating snapshot test coverage across IDE features.
- Verified by: Architectural code review verifying that IDE features consume database and diagnostic abstractions rather than raw filesystem or parser APIs.
- Violation handling: Pull requests introducing direct filesystem operations or non-standard diagnostic formats will be blocked from merging until refactored to use the database abstractions.
- Exception process: Exceptions require documented technical justification and approval by the language tooling architecture lead.
