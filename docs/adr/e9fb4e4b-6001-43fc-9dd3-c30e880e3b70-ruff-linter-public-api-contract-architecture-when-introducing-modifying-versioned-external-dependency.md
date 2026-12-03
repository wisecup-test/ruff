---
version: 2
name: e9fb4e4b-6001-43fc-9dd3-c30e880e3b70-ruff-linter-public-api-contract-architecture-when-introducing-modifying-versioned-external-dependency
description: "ruff_linter Public API Contract Architecture: When Introducing Modifying Versioned External Dependency"
metadata:
  actual:
    adr_id: e9fb4e4b-6001-43fc-9dd3-c30e880e3b70
    status: accepted
    candidate_group_id: 465278e4-0448-488f-87d4-5222305ef378
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# ruff_linter Public API Contract Architecture: When Introducing Modifying Versioned External Dependency

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- The linter module exposes core data structures, rule configurations, diagnostic emitters, and text-indexing components across module boundaries.
- Linter performance and incremental execution depend on deterministic serialization and cache-key computation for configuration state.
- Inconsistent public interfaces lead to tight coupling between consumer modules and internal implementation details.

## Problem Statement

Exposing internal data representations and disparate configuration mechanisms across linting rules and emission pipelines creates fragile contracts, hinders incremental caching, and complicates external integrations.

## Decision

- **R-E9FB4E4B-001** MUST: When introducing or modifying a versioned external dependency, developers MUST locate the project dependency manifest, inspect the authoritative lock artifact to determine the resolved version, and verify public API compatibility against that exact version.

## Policy Block

In scope:

- Public API surfaces of the linting engine, including diagnostic emitters, rule selector utilities, text locators, and suppression handlers.
- Rule submodules defining configurable behavior or custom options.

Out of scope:

- Private helper functions and internal module implementations not exposed outside their immediate source file.
- Test fixture modules and local test assertion helpers.

## Rationale

- Canonical constructors and builder methods prevent callers from depending on private struct layouts while enabling ergonomic, fluent configuration.
- Encapsulating module configurations in dedicated Settings structs with derived serialization and cache-key traits ensures deterministic execution across caching boundaries.
- Evidence across forty-two modules demonstrates systematic application of immutable accessors and builder contracts throughout the codebase.

## Consequences

Positive:

- Preserves encapsulation and prevents external coupling to internal struct representations.
- Guarantees compile-time type safety and deterministic cache-key generation for linter execution.
- Provides a predictable, uniform public API surface for callers and diagnostic emitters.

Negative:

- Requires writing and maintaining explicit constructor and builder methods across all public types.
- Increases the number of distinct configuration types across submodules.

## Alternatives

- Direct public struct field mutation (rejected)
  Rejected because: Exposing internal fields directly breaks encapsulation, prevents lazy computation or caching, and makes breaking changes unavoidable when internal representations evolve.
  When valid: Valid only for private data transfer objects restricted to a single source file.
- Global dynamic configuration registry using string keys (rejected)
  Rejected because: Untyped key-value configuration forfeits compile-time type safety, hinders deterministic serialization and cache key derivation, and increases runtime error rates.
  When valid: Valid in dynamic plugin architectures where types cannot be resolved at compile time.

## Risks

- Boilerplate overhead when writing fluent builder methods and dedicated settings structures for every rule.
  Mitigation: Utilize derive macros and standardized patterns across submodules to reduce manual method repetition.
  Owner: Engineering Team
- API surface divergence if new submodules fail to implement canonical constructor or accessor conventions.
  Mitigation: Enforce contract compliance during automated test suites and peer code reviews.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When constructing public types that require secondary indices or computed state, use lazy evaluation primitives to defer computation until requested by accessors.
- Implement configuration options within isolated module settings structs, deriving cache-key capabilities to preserve incremental execution correctness.

## Continuation Context

Verify commands:

- Discover the project workspace test runner and execute the unit and integration test suite covering public module interfaces.
- Execute the repository linting and static analysis harness to verify visibility constraints and trait derive completeness.

Accept when:

- All unit tests exercising constructors, builders, and accessor methods pass without error.
- Public module interfaces adhere to encapsulation constraints and compile with all declared trait derivations.

## Enforcement

- Verified by: Automated continuous integration test suites verifying public API contracts and trait implementations.
- Verified by: Peer code review auditing encapsulation and builder method signatures.
- Violation handling: Pull requests exposing mutable public fields or missing canonical constructors are blocked until refactored.
- Violation handling: Compilation failures or test regressions triggered by public interface mismatches must be resolved prior to merging.
- Exception process: Exceptions require approval from architectural maintainers with documented justification demonstrating performance necessity.
