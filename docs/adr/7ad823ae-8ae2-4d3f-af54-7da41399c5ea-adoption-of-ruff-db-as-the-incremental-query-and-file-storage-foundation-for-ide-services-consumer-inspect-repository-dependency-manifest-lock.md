---
version: 2
name: 7ad823ae-8ae2-4d3f-af54-7da41399c5ea-adoption-of-ruff-db-as-the-incremental-query-and-file-storage-foundation-for-ide-services-consumer-inspect-repository-dependency-manifest-lock
description: "Adoption of ruff_db as the Incremental Query and File Storage Foundation for IDE Services: Consumer Inspect Repository Dependency Manifest Lock"
metadata:
  actual:
    adr_id: 7ad823ae-8ae2-4d3f-af54-7da41399c5ea
    status: accepted
    candidate_group_id: e48b125d-bc0f-46a4-8af5-6adc02158965
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of ruff_db as the Incremental Query and File Storage Foundation for IDE Services: Consumer Inspect Repository Dependency Manifest Lock

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_ide`

Applies to:
- `src/**`

## Context

- Language server and IDE semantic operations require frequent querying of file contents, syntax trees, and symbol definitions across rapid user keystrokes.
- Repeatedly reading source files from disk and re-parsing abstract syntax trees imposes prohibitive latency and memory overhead.
- The project employs ruff_db across IDE modules to establish a centralized, incremental query database and virtual file abstraction.

## Problem Statement

Interactive IDE capabilities demand sub-millisecond responsiveness when analyzing syntax, tokens, and type relationships across source files, but re-reading files from disk and re-parsing ASTs on every editor event degrades performance and leads to state fragmentation across features.

## Decision

- **R-7AD823AE-001** MUST: The consumer MUST inspect the repository dependency manifest and lock artifact to resolve the exact locked version of ruff_db prior to introducing or updating database query integrations.

## Policy Block

In scope:

- All IDE service modules providing language capabilities including folding ranges, signature help, selection ranges, type hierarchies, semantic tokens, and inline hints.
- Any submodule performing syntax inspection, source text retrieval, or file-level diagnostic generation.

Out of scope:

- Standalone command-line runners that operate without incremental database contexts.
- External protocol serialization adapters that transform domain results into standard exchange schemas.

## Rationale

- Evidence demonstrates consistent adoption of ruff_db across folding ranges, signature help, selection ranges, type hierarchy, semantic tokens, and hints.
- Adopting ruff_db as the shared query database unifies file identity and AST access behind memoized query functions, ensuring synchronized state across all editor features.
- Decoupling feature logic from physical disk paths allows tests and language server runtimes to execute against virtual, in-memory file systems deterministically.

## Consequences

Positive:

- Eliminates redundant parsing by memoizing syntax trees and source slices across repeated IDE requests.
- Ensures deterministic position and range calculations across diverse IDE capabilities via shared file handles.
- Facilitates incremental recomputation when source files are modified during interactive editing sessions.

Negative:

- Tightly couples IDE feature implementations to the ruff_db query architecture and trait definitions.
- Increases in-memory footprint due to memoization of database queries, source text, and syntax trees.

## Alternatives

- Direct filesystem reads and ad-hoc AST parsing per IDE feature request (rejected)
  Rejected because: Introduces redundant disk input/output, eliminates incremental query caching across requests, and degrades interactive responsiveness.
  When valid: Only valid in lightweight standalone command-line scripts where persistent state caching is unnecessary.
- Stateless AST caching using detached in-memory document structures (rejected)
  Rejected because: Lacks dependency tracking across interdependent module changes, requiring full-graph recomputation on source edits.
  When valid: Valid in isolated single-file linters that do not track multi-file symbols or cross-module type hierarchies.

## Risks

- Tight architectural coupling of IDE feature logic to ruff_db trait signatures and data structures.
  Mitigation: Define clean public interface boundaries in IDE modules to decouple consumers from database query internal structures.
  Owner: engineering team
- Excessive memory retention in long-running processes due to persistent caching of parsed syntax trees.
  Mitigation: Implement query cache eviction policies and fine-grained dependency tracking within the database implementation.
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
- IDE service functions should accept the database trait reference as their first argument to participate in query memoization.
- Positional mappings between byte offsets and display diagnostics should utilize source text utilities provided by the core database crate.

## Continuation Context

Verify commands:

- Discover and execute the repository test suite to validate that IDE query implementations compile and pass all functional assertions.
- Run the repository structural checks to verify that no direct filesystem reads or independent AST parsers exist within IDE feature modules.

Accept when:

- All unit tests validating IDE language capabilities pass against the database query implementation.
- Static analysis checks verify that source representations and syntax trees are queried through ruff_db abstractions.

## Enforcement

- Verified by: Continuous integration test suites running end-to-end IDE feature validations.
- Verified by: Static architectural lint rules preventing raw filesystem access within IDE query modules.
- Violation handling: Pull requests introducing unmemoized file parsing or bypassing ruff_db interfaces are blocked at review.
- Violation handling: Code introducing direct file input/output in IDE crates must be refactored to consume the database handle.
- Exception process: Architectural exceptions permitting unmemoized parsing require review and sign-off by the language infrastructure maintainers.
- Exception process: Documented performance evaluations must demonstrate why database memoization is infeasible for the excepted path.
