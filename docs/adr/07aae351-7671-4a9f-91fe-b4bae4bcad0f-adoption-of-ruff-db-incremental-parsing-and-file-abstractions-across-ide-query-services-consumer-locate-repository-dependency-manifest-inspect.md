---
version: 2
name: 07aae351-7671-4a9f-91fe-b4bae4bcad0f-adoption-of-ruff-db-incremental-parsing-and-file-abstractions-across-ide-query-services-consumer-locate-repository-dependency-manifest-inspect
description: "Adoption of ruff_db Incremental Parsing and File Abstractions Across IDE Query Services: Consumer Locate Repository Dependency Manifest Inspect"
metadata:
  actual:
    adr_id: 07aae351-7671-4a9f-91fe-b4bae4bcad0f
    status: accepted
    candidate_group_id: 996e7d48-0511-4070-b972-a0a0ee5f554f
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of ruff_db Incremental Parsing and File Abstractions Across IDE Query Services: Consumer Locate Repository Dependency Manifest Inspect

Date: 2025-02-25
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_ide`

Applies to:
- `src/**`

## Context

- Language server features require frequent, low-latency access to accurate abstract syntax trees and file metadata in response to interactive editor events.
- Independent syntax tree generation across distinct language service endpoints causes repeated parsing overhead and inconsistent AST cache states.
- The codebase provides a central incremental compiler database module (`ruff_db`) that memoizes parsed modules and tracks file handles across queries.

## Problem Statement

Language server features must repeatedly analyze source files during active editing without imposing high latency or excessive memory churn from repeated AST construction across distinct features.

## Decision

- **R-07AAE351-001** MUST: The consumer MUST locate the repository dependency manifest and inspect the project lock artifact to verify the exact resolved version of the compiler database module before introducing or modifying query interfaces.

## Policy Block

In scope:

- All language server protocol query providers and IDE feature implementations within the editor support layer.
- All unit and snapshot test fixtures verifying IDE navigation, analysis, and code presentation features.

Out of scope:

- Standalone command-line interfaces that process inputs in a single batch without persistent database state.
- Low-level parsing submodules responsible for defining the underlying grammar and syntax tree data types.

## Rationale

- Adopting shared compiler database abstractions provides unified incremental memoization, avoiding redundant syntax tree construction across concurrent editor queries.
- Using uniform file handles across all language services guarantees consistent source span mapping and diagnostic attribution.
- Observed evidence across thirteen core language server modules proves that database-backed queries provide the necessary stability and performance for IDE operations.

## Consequences

Positive:

- Eliminates redundant syntax tree generation across concurrent language server capabilities like hover, call hierarchy, and semantic tokens.
- Guarantees cache coherence and incremental update invalidation when file contents change in active editor sessions.
- Standardizes span-based diagnostics and cursor resolution patterns across all IDE provider modules.

Negative:

- Language server features become coupled to compiler database interface lifecycles and query signature conventions.
- Constructing test harnesses requires initializing a mock or test database instance rather than passing raw string inputs directly.

## Alternatives

- Direct Per-Query AST Parsing from Source Strings (rejected)
  Rejected because: Causes redundant lexing and parsing across overlapping IDE requests, degrading editor responsiveness and increasing memory allocation overhead.
  When valid: Acceptable only in single-file command-line utilities where query memoization overhead outweighs parsing time.
- Thread-Local or Feature-Specific AST Caches (rejected)
  Rejected because: Introduces cache invalidation synchronization hazards across concurrent language server requests and fragments memory management.
  When valid: Acceptable when isolated experimental queries require bespoke AST augmentations unsupported by the compiler database.

## Risks

- Tight coupling between compiler database internals and IDE query modules could complicate independent database refactoring.
  Mitigation: Design query APIs to take abstract database interface references rather than concrete implementations.
  Owner: engineering team
- Overhead of database setup in lightweight unit tests could increase test suite execution times.
  Mitigation: Ensure test database fixtures provide lightweight mock builders that run without heavy filesystem dependencies.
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
- Construct language server queries around database reference arguments to facilitate incremental computation and test isolation.
- Ensure snapshot tests utilize project test database builders to mirror production query database lifecycles.

## Continuation Context

Verify commands:

- manifest_path=$(find . -maxdepth 2 -name "*manifest*" -o -name "*project*" -o -name "*[Cc]argo.toml*" | head -n 1) && [ -n "$manifest_path" ] && echo "Manifest discovered"
- find . -type f -exec grep -l "parsed_module" {} + | head -n 5 && echo "Database query pattern verified"

Accept when:

- All IDE analysis modules obtain parsed syntax trees exclusively via compiler database queries without independent re-parsing.
- Automated workspace test suites verify query determinism and snapshot parity across all language server providers.
- Compilation and static analysis checks pass with zero unresolved database dependency references.

## Enforcement

- Verified by: Automated continuous integration test execution ensuring all language feature queries compile against database bounds.
- Verified by: Code review verifications preventing direct lexing or unmemoized AST construction in language service modules.
- Violation handling: Pull requests introducing ad-hoc AST parsers or bypassing database abstractions are rejected during automated review.
- Violation handling: Violations flagged during development must be refactored to consume the standard database query abstractions.
- Exception process: Submit architectural review requests detailing performance or design blockers preventing the use of compiler database query interfaces.
- Exception process: Document the technical necessity and isolation plan for any localized parsing exceptions in the query module documentation.
