---
version: 2
name: c37fe1e7-0e63-4da7-8b10-705dd743601d-ty-project-db-query-database-interface-adoption-ide-intelligence-operations-including-symbol-index
description: "ty_project::Db Query Database Interface Adoption: Ide Intelligence Operations Including Symbol Index"
metadata:
  actual:
    adr_id: c37fe1e7-0e63-4da7-8b10-705dd743601d
    status: accepted
    candidate_group_id: f946bc54-d447-40ee-9afa-82d65b378aa5
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# ty_project::Db Query Database Interface Adoption: Ide Intelligence Operations Including Symbol Index

Date: 2026-03-30
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_ide`

Applies to:
- `src/**`

## Context

- IDE features such as code actions, document symbols, workspace symbols, and fuzzy symbol matching require access to parsed syntax trees, semantic models, and file paths.
- Directly reading files and recalculating semantic information on every editor request introduces latency and violates compiler caching mechanisms.
- The codebase standardizes on an internal query-driven architecture where semantic facts are memoized and retrieved through a consolidated database trait.

## Problem Statement

IDE intelligence services require consistent, low-latency access to source files, abstract syntax trees, and semantic models without managing cache lifecycles or invoking redundant disk I/O.

## Decision

- **R-C37FE1E7-001** MUST: IDE intelligence operations, including symbol index generation, symbol resolution, and code action diagnostics, MUST receive compiler and project state exclusively through the ty_project::Db trait interface.

## Policy Block

In scope:

- All language server protocol and IDE feature submodules providing code actions, symbols, and diagnostics.
- Associated test modules validating editor features against in-memory source representations.

Out of scope:

- Standalone external utilities that do not participate in semantic query computation.
- Low-level database engine implementation internals defining the storage layer itself.

## Rationale

- Consistent usage of ty_project::Db guarantees that all IDE queries operate on shared, memoized semantic facts produced by the compiler core.
- Relying on the database trait enables tests to instantiate lightweight in-memory databases with virtual filesystems, keeping tests fast and deterministic.
- Centralizing access through the database trait maintains clear boundaries between editor query logic and compiler state storage.

## Consequences

Positive:

- Uniform query interface across all IDE capabilities enables consistent incremental computation and caching.
- Decoupling IDE logic from physical storage allows fast, fully isolated in-memory unit and snapshot testing.
- Semantic data structures and project metadata remain synchronized across disparate IDE actions.

Negative:

- Trait indirection introduces lifetime and generic parameter constraints across IDE function signatures.
- New IDE features require familiarity with the query database lifecycle and snapshot testing conventions.

## Alternatives

- Direct File System Access and Independent AST Parsing (rejected)
  Rejected because: Bypassing the shared database prevents incremental query caching, duplicates parsing overhead across IDE features, and degrades responsiveness.
  When valid: Valid only in standalone command-line scripts where no compilation server or multi-query context exists.
- Concrete Database Struct Binding (rejected)
  Rejected because: Binding IDE endpoints directly to a concrete database type prevents substitution with lightweight in-memory test databases and restricts database re-architecture.
  When valid: Valid only in isolated prototype modules where trait indirection introduces premature complexity.

## Risks

- Overly broad database interfaces could lead to tight coupling between IDE features and compiler internals.
  Mitigation: Maintain clean trait segregation so IDE modules only depend on the database queries they actively require.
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
- Implement IDE capabilities as pure query consumer functions taking database references and input descriptors.
- Construct unit test cases using in-memory database test builders to verify functionality via snapshot assertions without disk operations.

## Continuation Context

Verify commands:

- Discover the repository test execution runner from project configuration and execute all IDE service test suites.
- Discover the repository static analysis and linting verification scripts to confirm trait interface adherence across IDE modules.

Accept when:

- All IDE capability unit and snapshot test suites pass successfully using in-memory database instances.
- All public IDE feature entry points accept ty_project::Db query abstractions and compile without direct file system access dependencies.

## Enforcement

- Verified by: Continuous integration test suites executing IDE feature tests against test database harnesses.
- Verified by: Automated static analysis and code review ensuring no unauthorized file I/O operations exist in IDE modules.
- Violation handling: Pull requests violating the trait abstraction or performing direct disk access will fail review and automated checks.
- Violation handling: Non-compliant code must be refactored to consume ty_project::Db before merging.
- Exception process: Submit an architectural exception request detailing why the feature cannot consume state via ty_project::Db.
- Exception process: Obtain explicit review approval from language tooling leads before introducing external state management.
