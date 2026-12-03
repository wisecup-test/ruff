---
version: 2
name: 060d8452-7876-4b01-9cca-43fc83f0533a-noderefequalitykey-module-for-identity-based-ast-comment-mapping-comment-association-tables-use-noderefequalitykey-map
description: "NodeRefEqualityKey Module for Identity-Based AST Comment Mapping: Comment Association Tables Use Noderefequalitykey Map"
metadata:
  actual:
    adr_id: 060d8452-7876-4b01-9cca-43fc83f0533a
    status: accepted
    candidate_group_id: cc2a907c-e45e-4876-b363-5fb490184f6f
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/comments/**
---

# NodeRefEqualityKey Module for Identity-Based AST Comment Mapping: Comment Association Tables Use Noderefequalitykey Map

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/comments/**`

## Context

- Syntax trees frequently contain duplicate or structurally identical statements that evaluate to the same value under structural equality comparisons.
- Attaching leading and trailing trivia or comments to specific AST node occurrences requires associating comments with unique node instances rather than matching identical node structures.
- The codebase establishes NodeRefEqualityKey to wrap AnyNodeRef, enforcing reference-based equality and hashing across comment maps and AST visitors.

## Problem Statement

When formatting source code, multiple syntax tree nodes may share identical structural representations and properties. Relying on structural equality causes comment maps to collide or misplace comments among identical nodes. The formatting architecture requires an unambiguous identity mechanism that keys comments to the exact memory occurrence of an AST node without requiring invasive mutation of the underlying syntax tree definitions.

## Decision

- **R-060D8452-001** MUST: Comment association tables MUST use NodeRefEqualityKey as the map key when associating trivia and comments with AnyNodeRef syntax nodes, ensuring identity-based equality rather than structural AST value equality.

## Policy Block

In scope:

- AST comment attachment, comment placement visitors, and trivia formatting passes that associate comments with syntax nodes.
- Any map or lookup table indexing AST nodes by identity during code formatting.

Out of scope:

- AST transformations or linters that require semantic or structural equality comparisons of syntax tree nodes.
- Cross-process serialization where memory addresses and reference identities are not preserved.

Exceptions:

- **EXC-20-001** A dedicated unique integer index is explicitly assigned to every AST node during parsing and is used as the table key instead of pointer reference identity.
  Approval: Formatting Architecture Team
  Documentation: Document the indexing scheme and node lifetime guarantees in the module documentation.

## Rationale

- Reference-based identity via NodeRefEqualityKey decouples comment attachment from structural AST node equality, preventing comment collisions across structurally indistinguishable nodes.
- Wrapping AnyNodeRef within NodeRefEqualityKey encapsulates pointer-based equality and hashing semantics, preventing accidental leaks of reference comparison logic into general AST traversal routines.
- Evidence from unit tests and debug snapshots confirms that distinct heap or stack allocations of identical statements evaluate to distinct keys, guaranteeing correct 1:1 comment assignment.

## Consequences

Positive:

- Eliminates comment placement ambiguity across identical syntax constructs such as break or continue statements.
- Provides zero-allocation keying by borrowing AST node references directly into NodeRefEqualityKey.
- Centralizes reference hashing and equality logic into a single dedicated module, keeping AST node definitions clean.

Negative:

- Keys cannot outlive the referenced syntax tree nodes due to borrowed pointer lifetime dependencies.
- Cloned or relocated AST nodes produce different keys, preventing key reuse across AST restructuring passes.

## Alternatives

- Structural equality keying using standard AST node equality implementations (rejected)
  Rejected because: Collides identical syntax nodes such as repeated continue or break statements, causing comments from one node to overwrite or merge into another.
  When valid: Valid only when all AST nodes possess guaranteed unique text spans and partial or synthetic nodes never share identical ranges.
- Explicit unique monotonic node identifiers attached directly to every AST node structure (rejected)
  Rejected because: Increases AST node memory footprint across the entire compiler pipeline and imposes mutation overhead during node construction.
  When valid: Valid when AST nodes are already arena-allocated with mandatory unique sequential identifier fields.

## Risks

- Dangling pointer or lifetime invalidation if the underlying syntax tree is moved or reallocated while NodeRefEqualityKey references remain active.
  Mitigation: Enforce borrow checker lifetime bounds ensuring NodeRefEqualityKey borrows the AST tree and cannot outlive the parent syntax tree allocation.
  Owner: Engineering Team
- Accidental hashing of non-identical allocations when AST nodes are cloned prior to comment lookup.
  Mitigation: Prohibit AST node cloning during comment placement passes and verify node identity in debug assertions.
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
- When indexing AST nodes in comment maps, convert syntax node references into NodeRefEqualityKey instances via from_ref or standard conversion traits rather than implementing custom pointer hashing.
- Ensure syntax tree allocations remain stationary throughout the formatting lifecycle because reference-based keys rely on memory addresses of the node references.

## Continuation Context

Verify commands:

- Discover and execute the repository unit test suite targeting the comment key and formatting modules.
- Discover and execute the repository snapshot tests to verify comment placement formatting stability.
- Discover and run the project code quality and lint checks across the formatting crate.

Accept when:

- All unit tests verifying reference equality and inequality for syntax node keys pass without failure.
- All snapshot tests verifying comment placement and formatting output match expected baselines.
- Static type analysis and borrow checker validations pass without lifetime or reference errors.

## Enforcement

- Verified by: Continuous integration test suites executing unit and snapshot tests.
- Verified by: Automated code formatting and linter checks in the verification pipeline.
- Verified by: Peer code review for changes involving comment placement and AST mapping.
- Violation handling: Pull requests introducing direct structural comparisons in comment maps will be blocked by automated test regressions or reviewer rejection.
- Violation handling: Code changes causing comment key collisions will fail snapshot testing in continuous integration.
- Exception process: Submit an architectural review request to the module maintainers outlining why structural or integer-based indexing is required.
- Exception process: Obtain sign-off from a core formatting maintainer and provide comprehensive snapshot test coverage for the alternative scheme.
