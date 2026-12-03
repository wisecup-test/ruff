---
version: 2
name: 07f89ffa-f449-42ad-adf8-5410b90a5ae2-adoption-of-std-collections-btreemap-for-deterministic-ordered-collections-developers-use-std-collections-btreemap-when
description: "Adoption of std::collections::BTreeMap for Deterministic Ordered Collections: Developers Use Std Collections Btreemap When"
metadata:
  actual:
    adr_id: 07f89ffa-f449-42ad-adf8-5410b90a5ae2
    status: accepted
    candidate_group_id: 36b1130b-cc2b-4bdd-bb19-ba9c9f1a4a08
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of std::collections::BTreeMap for Deterministic Ordered Collections: Developers Use Std Collections Btreemap When

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- Static analysis identified recurring imports of std::collections::BTreeMap across message formatting, suppression mapping, and syntax inspection components.
- Linter diagnostic output and suppression directives require deterministic ordering to prevent non-reproducible test failures and unstable output sequences.
- Standard collection types from the language environment are utilized to provide ordered mapping semantics without introducing external runtime dependencies.

## Problem Statement

Diagnostic emitter pipelines and rule evaluation engines require stable, deterministic iteration orders across rule executions, suppression directives, and serialized snapshots. Hashed associative collections introduce non-deterministic traversal sequences across process runs, which risks output instability and inconsistent snapshot evaluations unless an ordered map data structure is systematically utilized.

## Decision

- **R-07F89FFA-001** MUST: Developers MUST use std::collections::BTreeMap when maintaining associative collections whose keys require stable, deterministic iteration order across compiler and linter execution passes.

## Policy Block

In scope:

- Diagnostic output formatting and grouped emission routines.
- Source suppression parsing, directive mapping, and inline exemption tables.
- AST rule evaluation passes where iteration sequence influences emitted diagnostics.

Out of scope:

- Internal temporary lookups where ordering has no observable effect on output.
- Performance-critical inner loops where constant-time hash lookups are strictly required and keys are not iterated for serialized output.

Exceptions:

- **EXC-20-001** A high-throughput inner loop requires constant-time lookup performance and iteration order is never exposed to diagnostics, output formatting, or snapshot tests.
  Approval: Architecture review by the compiler infrastructure team.
  Documentation: Document benchmark results and non-observable ordering guarantees in the pull request description.

## Rationale

- Evidence across multiple linter modules demonstrates consistent usage of std::collections::BTreeMap to preserve deterministic key ordering.
- Deterministic traversal guarantees that emitted diagnostics, generated suppression edits, and test snapshots remain reproducible across varied execution environments.
- Utilizing core standard library collection capabilities avoids introducing third-party external dependencies for fundamental map data structures.

## Consequences

Positive:

- Guarantees reproducible diagnostic ordering across test runs and command-line output streams.
- Eliminates non-deterministic failures in snapshot testing frameworks.
- Provides natural sort order for source positions, line ranges, and diagnostic codes without secondary sorting passes.

Negative:

- Incurs logarithmic time complexity for insertions and lookups compared to average constant-time complexity of hash maps.
- Requires stored keys to satisfy total ordering trait constraints.

## Alternatives

- Standard hashed associative map collections (rejected)
  Rejected because: Randomized hash state produces non-deterministic iteration sequences, causing inconsistent diagnostic output order and unstable snapshot test assertions.
  When valid: When key iteration order does not affect output and constant-time search performance is paramount.
- Hashed map collections coupled with explicit vector sorting passes (rejected)
  Rejected because: Requires manual post-collection sorting passes that increase code complexity, introduce allocation overhead, and risk omissions leading to non-deterministic output.
  When valid: When bulk insertions occur once and sorting is only performed during a final presentation phase.

## Risks

- Logarithmic lookup and insertion overhead may impact throughput in hot rule checking paths with very large collections.
  Mitigation: Profile rule execution passes with large synthetic source files and isolate non-ordered lookups where ordering invariants are not required.
  Owner: Linter Infrastructure Team
- Accidental introduction of non-deterministic hash maps in diagnostic emission code paths.
  Mitigation: Automate code quality checks and pull request reviews to enforce ordered collection usage in diagnostic-facing subsystems.
  Owner: Linter Infrastructure Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Identify map usages across diagnostic emitters and ensure collection keys satisfy natural ordering requirements.
- Review test snapshot assertions when transitioning existing collections to verify stable serialized output formatting.

## Continuation Context

Verify commands:

- Discover the workspace test runner from the repository configuration and execute the test suite across diagnostic and suppression modules.
- Discover the workspace linting and static analysis scripts from the build configuration and verify that collection usage complies with deterministic ordering policies.

Accept when:

- All unit tests and snapshot assertion suites pass with identical serialized outputs across repeated runs.
- Static verification scripts complete with zero violations regarding collection usage in diagnostic pipelines.

## Enforcement

- Verified by: Automated continuous integration test suites executing snapshot comparison tests.
- Verified by: Code review checks validating collection choices in new diagnostic emitters and rule implementations.
- Violation handling: Pull requests introducing non-deterministic collections into diagnostic-facing or snapshot-verified pipelines are blocked until resolved.
- Violation handling: Test snapshot discrepancies caused by unstable collection traversal will trigger automated build failure.
- Exception process: Submit an architectural review request with benchmark data demonstrating significant performance gains and proof that ordering is non-observable.
