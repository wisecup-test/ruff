---
version: 2
name: 26b64a49-fe5d-49a2-8f4f-df92840e49e8-adoption-of-indexer-indexer-core-module-before-implementing-changes-dependency-coupled-indexing
description: "Adoption of indexer::Indexer Core Module: Before Implementing Changes Dependency Coupled Indexing"
metadata:
  actual:
    adr_id: 26b64a49-fe5d-49a2-8f4f-df92840e49e8
    status: accepted
    candidate_group_id: 0ff6b980-6c13-4f78-9f1f-83dbaf4dce57
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_index
    paths:
      - src/**
---

# Adoption of indexer::Indexer Core Module: Before Implementing Changes Dependency Coupled Indexing

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_index`

Applies to:
- `src/**`

## Context

- Source code analysis and syntax navigation require tracking byte offsets, line offsets, and token boundaries.
- Without a standardized indexing interface, distinct components independently parse and recalculate source positions, introducing duplicate logic and potential index divergence.
- The codebase establishes the indexer::Indexer module to consolidate source text indexing into a unified component.

## Problem Statement

Decentralized calculation of source code offsets and token boundaries across syntax analysis passes introduces redundant parsing, memory overhead, and inconsistent position mappings.

## Decision

- **R-26B64A49-001** MUST: Before implementing changes to dependency-coupled indexing modules, consumers MUST inspect the project lock resolution artifact to identify exact resolved versions and confirm API compatibility against official documentation.

## Policy Block

In scope:

- Modules performing source text indexing, line offset resolution, or lexical token mapping.
- Internal libraries coordinating syntax navigation and source position translation.

Out of scope:

- Pure AST transformation passes that operate solely on pre-computed node ranges without direct buffer indexing.
- Components interacting strictly with pre-formatted diagnostic outputs that require no positional resolution.

## Rationale

- Centralizing positional queries within indexer::Indexer guarantees uniform offset translation across all consumers.
- Encapsulating index structures prevents repetitive scanning of source buffers during syntax traversal.
- Providing a shared indexing module establishes an isolated boundary for performance optimizations such as sparse or pre-indexed line maps.

## Consequences

Positive:

- Consolidates offset and line calculation logic into a single authoritative component.
- Reduces redundant parsing passes across multiple syntax analysis features.
- Simplifies maintenance by providing a single interface for source index queries.

Negative:

- Requires downstream components to accept dependency coupling to the indexer::Indexer interface.
- Introduces memory allocation overhead when maintaining index structures for transient analysis passes.

## Alternatives

- Decentralized on-demand line and byte scanning directly in consumer modules (rejected)
  Rejected because: Duplicating buffer traversal across distinct syntax passes risks inconsistent index offsets and multiplies compute overhead.
  When valid: Only valid in trivial single-file scripts with minimal parsing requirements.
- Embedding indexing calculations directly into the AST parser nodes (rejected)
  Rejected because: Tightly coupling positional indexing with AST node definitions bloats AST memory footprint and prevents independent indexing workflows.
  When valid: When the AST format strictly dictates inline node offset persistence.

## Risks

- High memory consumption if indexer::Indexer instances persist longer than necessary in memory-constrained environments.
  Mitigation: Design index structures to be ephemeral or reuse allocated buffer capacity across analysis passes.
  Owner: engineering team
- Performance bottlenecks if indexer::Indexer recomputes entire line tables for incremental updates.
  Mitigation: Profile lookup methods and implement optimized binary search or sparse indexing for large source inputs.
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
- Initialize indexer::Indexer with immutable references to the source buffer to prevent synchronization drift.
- Ensure offset lookup routines provide boundary validation to guard against out-of-bounds slice indexing.

## Continuation Context

Verify commands:

- Discover and run the project test runner to execute the test suite covering the indexing module.
- Discover and invoke the project static analysis suite to verify type correctness and boundary enforcement across indexer consumers.

Accept when:

- All test suites exercising indexer::Indexer offset calculations pass without regressions.
- Static analysis confirms all source position lookups route through the indexer::Indexer interface without ad-hoc indexing logic.

## Enforcement

- Verified by: Automated pipeline checks executing unit and integration test suites on proposed changes.
- Verified by: Peer review verifying adherence to the indexer::Indexer interface boundaries.
- Violation handling: Code introducing independent or ad-hoc source indexing logic will be blocked in code review.
- Violation handling: Violating pull requests must refactor source position calculations into the indexer::Indexer component.
- Exception process: Exceptions require review and approval from architectural module maintainers.
- Exception process: Approved exceptions must document the rationale for bypassing centralized indexing in a dedicated tracking issue.
