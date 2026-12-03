---
version: 2
name: 90571580-bfa4-43e5-8702-2b0d94841446-ruff-text-size-ranged-trait-for-uniform-source-range-representation-internal-syntactic-entities-tokens-documentation-nodes
description: "ruff_text_size Ranged Trait for Uniform Source Range Representation: Internal Syntactic Entities Tokens Documentation Nodes"
metadata:
  actual:
    adr_id: 90571580-bfa4-43e5-8702-2b0d94841446
    status: accepted
    candidate_group_id: 68bffc3e-98cf-4e04-b42a-ab25b1008227
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# ruff_text_size Ranged Trait for Uniform Source Range Representation: Internal Syntactic Entities Tokens Documentation Nodes

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_ide`

Applies to:
- `src/**`

## Context

- Language intelligence features require precise source text coordinate tracking across parsing, semantic analysis, and user-facing IDE capabilities.
- Multiple compiler and IDE modules must locate and slice text intervals across AST nodes, tokens, and formatted docstring blocks without duplicating span logic.
- A shared core library provides dedicated range abstractions to maintain consistency across independent query routines.

## Problem Statement

Handling source code coordinates using primitive integer pairs or disparate internal representations across parsing, reference indexing, and docstring formatting causes subtle coordinate translation defects and inconsistent API contracts across language tooling components.

## Decision

- **R-90571580-001** MUST: All internal syntactic entities, tokens, and documentation nodes representing source code spans MUST implement the ruff_text_size::Ranged trait for text coordinate extraction.

## Policy Block

In scope:

- Source code span extraction, offset navigation, and cursor positioning across language server and IDE query modules.
- Syntactic element range calculations and docstring structural slice operations.

Out of scope:

- External serialization boundaries where standard language server protocol byte offsets or line and column structures are mandated.
- Non-textual data structures and metadata caches that do not correspond to source text spans.

## Rationale

- Adopting ruff_text_size and its Ranged trait guarantees unified coordinate handling across all syntax tree nodes, tokens, and IDE query responses.
- Observed implementations across definition resolution, docstring rendering, and reference queries demonstrate consistent reliance on this abstraction for span calculations.

## Consequences

Positive:

- Ensures consistent, type-safe source position calculations across definition finding, reference indexing, and docstring rendering.
- Eliminates boundary conversion overhead between AST elements, tokens, and semantic query processors.
- Prevents coordinate mismatch defects and off-by-one errors across IDE features.

Negative:

- Subsystem implementations are tightly coupled to the core text sizing library for span representations.
- Adapters are required to translate unified range structures into external protocol representations at system boundaries.

## Alternatives

- Primitive integer tuples for source range representation (rejected)
  Rejected because: Lacks semantic type safety, permits accidental index inversion, and requires ad-hoc coordinate conversions across query boundaries.
  When valid: When interoperating with low-level foreign function interfaces that mandate primitive integer structures.
- Subsystem-specific range traits defined independently across modules (rejected)
  Rejected because: Creates architectural fragmentation, duplicate trait definitions, and friction when passing parsed structures to IDE services.
  When valid: When subsystems operate on mutually incompatible coordinate systems.

## Risks

- Upstream changes to the core text sizing library could break span calculations across multiple IDE modules.
  Mitigation: Enforce lockfile verification and validate semantic behavior with regression test suites across all supported query types.
  Owner: Language Tooling Team
- Potential coordinate mismatch when translating text ranges to external protocol line and character representations.
  Mitigation: Confine external protocol conversions to dedicated boundary adapters using centralized range translation utilities.
  Owner: Language Server Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Implement the standard range trait on custom intermediate structures that correspond to contiguous source spans.
- Retain dedicated text range types until crossing external protocol boundaries where serializable coordinate structures are required.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution command from the repository configuration and run the test suite covering IDE navigation and docstring rendering.
- Execute the repository static analysis and linting command to ensure all source range queries adhere to the standard trait contracts without raw span manipulations.

Accept when:

- All automated test suites covering language intelligence, definition lookup, reference searching, and docstring formatting pass cleanly.
- All internal syntactic and docstring constructs exposing source text coordinates adhere to the unified range trait.

## Enforcement

- Verified by: Automated continuous integration checks validating type compliance across query interfaces.
- Verified by: Peer code review on all pull requests introducing or modifying source text span extraction.
- Violation handling: Pull requests introducing raw primitive index offsets or redundant range traits will be blocked at continuous integration.
- Violation handling: Code violating range representation standards must be refactored to implement the standard range trait prior to approval.
- Exception process: Submit an architectural exception request detailing the boundary constraints that prevent implementing the unified range trait.
- Exception process: Obtain approval from the core tooling maintainers prior to merging bespoke coordinate representations.
