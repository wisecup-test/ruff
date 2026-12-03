---
version: 2
name: 1b876e06-f073-40aa-8034-03371f045154-adoption-of-std-collections-btreeset-for-deterministic-configuration-and-state-collections-diagnostic-fix-generators-import-requirement-validators
description: "Adoption of std::collections::BTreeSet for Deterministic Configuration and State Collections: Diagnostic Fix Generators Import Requirement Validators"
metadata:
  actual:
    adr_id: 1b876e06-f073-40aa-8034-03371f045154
    status: accepted
    candidate_group_id: 4a80f43a-4e01-4012-a57b-649907800098
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/fix/**
      - src/rules/**
---

# Adoption of std::collections::BTreeSet for Deterministic Configuration and State Collections: Diagnostic Fix Generators Import Requirement Validators

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/fix/**`
- `src/rules/**`

## Context

- Linter configuration settings and rule option definitions require strict determinism across execution runs to ensure reproducible analysis results.
- Derivation of caching and serialization traits across configuration structures demands canonical element ordering that hash-based collections do not provide by default.
- Fix application and rule-specific import declarations rely on ordered set semantics to avoid non-deterministic source code mutations and flaky test assertions.

## Problem Statement

Non-deterministic collection iteration in rule configurations and diagnostic fix structures creates inconsistent cache keys, produces non-reproducible serialization outputs, and leads to non-deterministic code transformations across execution environments.

## Decision

- **R-1B876E06-001** SHOULD: Diagnostic fix generators and import requirement validators SHOULD construct sets via std::collections::BTreeSet from iterators when deterministic ordering influences patch application.

## Policy Block

In scope:

- Configuration setting models that derive caching, serialization, and equality contracts.
- Rule option declarations and import requirement definitions within linter submodules.
- Diagnostic collection structures and fix generation pipelines requiring deterministic ordering.

Out of scope:

- Internal temporary loops and local function scopes where collection elements are immediately discarded.
- High-throughput graph traversal routines where performance constraints necessitate un-ordered hashing.

Exceptions:

- **EXC-20-001** A transient calculation requires maximum insertion throughput and elements are never serialized or used in cache computation.
  Approval: Core Architecture Review
  Documentation: Document rationale in the internal module documentation explaining why deterministic order is unnecessary.

## Rationale

- std::collections::BTreeSet maintains elements in sorted order, providing stable serialization and deterministic hashing for cache key generation.
- Empirical evidence across rule setting modules demonstrates consistent reliance on std::collections::BTreeSet for rule ignore lists, required imports, and decorator configurations.
- Avoiding hash-dependent iteration eliminates non-deterministic diffs and test instability across different host platforms and runtime executions.

## Consequences

Positive:

- Guarantees reproducible cache keys and deterministic serialization across all linter configuration structs.
- Eliminates non-deterministic test snapshots and source code modification sequences during automated fix application.
- Provides consistent ordering semantics across all rule configuration definitions.

Negative:

- Incurs logarithmic time complexity for lookups and insertions compared to constant-time hash table alternatives.
- Requires all element types stored in the collection to implement total ordering contracts.

## Alternatives

- Standard library hash sets with default hashing algorithms (rejected)
  Rejected because: Randomized hashing causes non-deterministic iteration order, invalidating cache keys and generating unstable serialization.
  When valid: Valid only in standalone scripts where ordering, caching, and serialization reproducibility are not required.
- Fast deterministic non-cryptographic hash sets (rejected)
  Rejected because: While fast for local lookups, iteration order remains dependent on hash table bucket layouts and lacks canonical sorting.
  When valid: Valid for local intermediate deduplication buffers within isolated internal algorithms.

## Risks

- Logarithmic lookup and insertion overhead could impact performance on exceptionally large collections.
  Mitigation: Profile configuration parsing and limit collection sizes by keeping rule option sets small and focused.
  Owner: engineering team
- Failure to implement total ordering traits on new custom types could block integration into configuration structures.
  Mitigation: Ensure domain models intended for configuration options implement total ordering and equality traits.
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
- Derive standard trait implementations for total ordering, equality, and serialization on all types intended for inclusion in configuration set collections.
- When converting external sequences into configuration options, instantiate ordered sets via collection iterator construction to enforce immediate sorting and deduplication.

## Continuation Context

Verify commands:

- Discover the workspace verification runner from repository metadata and execute the test suite across all rule packages.
- Discover and run static analysis checks defined in the repository to ensure all configuration models adhere to trait requirements.

Accept when:

- All configuration and rule setting unit tests pass with zero non-deterministic snapshot variances.
- All collection fields in configuration structs implement deterministic ordering and pass cache key consistency validations.

## Enforcement

- Verified by: Automated continuous integration test suites verifying snapshot stability and deterministic fix generation.
- Verified by: Peer code review auditing all new configuration structs and rule settings for proper collection type usage.
- Violation handling: Pull requests introducing non-deterministic collections into configuration or cache-affecting structures must be blocked until converted to ordered sets.
- Violation handling: Static test failures caused by order-dependent diffs will trigger immediate build rejection.
- Exception process: Submit an architectural review request detailing performance benchmarks and proving that the collection has no impact on caching, serialization, or user-visible ordering.
