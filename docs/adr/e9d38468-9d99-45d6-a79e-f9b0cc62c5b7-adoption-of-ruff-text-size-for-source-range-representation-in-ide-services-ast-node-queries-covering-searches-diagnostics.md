---
version: 2
name: e9d38468-9d99-45d6-a79e-f9b0cc62c5b7-adoption-of-ruff-text-size-for-source-range-representation-in-ide-services-ast-node-queries-covering-searches-diagnostics
description: "Adoption of ruff_text_size for Source Range Representation in IDE Services: Ast Node Queries Covering Searches Diagnostics"
metadata:
  actual:
    adr_id: e9d38468-9d99-45d6-a79e-f9b0cc62c5b7
    status: accepted
    candidate_group_id: 0937ac36-f359-4df9-82ea-2562a9300905
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of ruff_text_size for Source Range Representation in IDE Services: Ast Node Queries Covering Searches Diagnostics

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_ide`

Applies to:
- `src/**`

## Context

- IDE language intelligence capabilities require precise, unambiguous representation of source code spans for diagnostics, code actions, and hints
- Raw integer offsets or string indices introduce unit ambiguity between byte positions, unicode scalar values, and display columns
- Multiple language service features coordinate across syntax tree queries and semantic database snapshots using shared spatial coordinates

## Problem Statement

Language intelligence features in the IDE layer must reliably locate, highlight, and rewrite code across syntax structures without encountering off-by-one bugs, slice errors, or unit mismatches between byte offsets and character positions.

## Decision

- **R-E9D38468-001** SHOULD: AST node queries, covering node searches, and diagnostics generation SHOULD directly consume TextRange spans provided by source analysis queries to maintain coordinate consistency across syntax transformations.

## Policy Block

In scope:

- Implementation of IDE language intelligence features including code actions, inlay hints, and diagnostic markers
- Modules responsible for AST node range resolution and source text coordinate transformation

Out of scope:

- Low-level byte streams or external protocol serialization layers that require protocol-specific wire encodings
- Non-spatial language service components that do not interact with source document ranges or token positions

Exceptions:

- **EXC-001** Interfacing with external protocol boundaries that mandate UTF-16 code units or line-column zero-indexed objects
  Approval: Tooling Architecture Team
  Documentation: Document protocol boundary conversion adapters in the integration module

## Rationale

- Adopting ruff_text_size establishes a single type-safe source of truth for text ranges shared between AST nodes, database queries, and editor actions
- Using dedicated TextRange and TextSize types prevents accidental raw integer arithmetic and guarantees valid coordinate ordering at construction time
- Direct alignment with AST query functions simplifies diagnostic annotations and code fix implementations without intermediate conversion layers

## Consequences

Positive:

- Guarantees compile-time safety and prevents coordinate unit confusion across IDE analysis and diagnostic pipelines
- Ensures zero-cost, seamless interoperability with AST navigation queries and semantic database representations
- Eliminates common range arithmetic mistakes through strongly typed TextRange and TextSize abstractions

Negative:

- Couples IDE feature implementations directly to the coordinate primitives of the ruff_text_size library
- Requires explicit wrapping and unwrapping when interfacing with external protocols expecting line and column coordinates

## Alternatives

- Native integer tuples for byte start and end offsets (rejected)
  Rejected because: Lacks semantic type safety, invites offset arithmetic bugs, and risks coordinate confusion between byte offsets and character positions
  When valid: Minimal isolated scripts with no dependencies on syntax tree or language server infrastructure
- Adoption of ruff_text_size primitives across language service modules (accepted)
  Rejected because: None; provides unified coordinate types shared with AST and semantic database abstractions
  When valid: Core IDE capabilities requiring high-performance, strongly typed source position indexing

## Risks

- Coupling IDE language features directly to the text coordinate data model of an external core library
  Mitigation: Encapsulate range manipulations within language service boundaries and rely on shared coordinate traits
  Owner: Tooling Architecture Team
- Off-by-one errors or range inversion when manually creating text sizes from source string measurements
  Mitigation: Mandate helper constructors that validate start boundary less than or equal to end boundary
  Owner: IDE Development Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Source coordinate extraction in language feature tests should parse marker tags from dedented test inputs to initialize TextRange structures without hardcoding numeric offsets
- When interfacing with syntax tree queries and diagnostic fix builders, pass TextRange instances directly into covering node selectors and safe edit constructors

## Continuation Context

Verify commands:

- # Discover the project build system and execute the primary test suite for IDE modules
- # Discover and run static analysis checks validating range type usage across language feature crates

Accept when:

- All IDE language service test suites pass including snapshot assertions
- Code actions and hint generators exclusively use TextRange and TextSize for source span representations without raw offset leaks

## Enforcement

- Verified by: Automated continuous integration build checks verifying strict type conformance across language feature crates
- Verified by: Code review gating public API contracts in IDE service modules against raw integer offset exposures
- Violation handling: Build failures caused by compiler type mismatches when passing raw integers instead of coordinate primitives
- Violation handling: Rejection of pull requests introducing unvalidated index arithmetic or bypassing range types in public interfaces
- Exception process: Submit an architecture exception request detailing why protocol boundaries cannot use native TextRange adapters
- Exception process: Require review and written sign-off from the tooling architecture team before merging custom range abstractions
