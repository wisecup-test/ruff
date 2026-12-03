---
version: 2
name: e8c396ea-7755-4ac0-87f7-16a08148c31e-adoption-of-ruff-python-ast-for-formatter-syntax-representation-and-node-keying-comment-association-node-tracking-routines-reference
description: "Adoption of ruff_python_ast for Formatter Syntax Representation and Node Keying: Comment Association Node Tracking Routines Reference"
metadata:
  actual:
    adr_id: e8c396ea-7755-4ac0-87f7-16a08148c31e
    status: accepted
    candidate_group_id: 8f1b7425-30ce-40e7-bd34-32a43c72ad7a
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/comments/**
      - src/statement/**
---

# Adoption of ruff_python_ast for Formatter Syntax Representation and Node Keying: Comment Association Node Tracking Routines Reference

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/comments/**`
- `src/statement/**`

## Context

- The code formatting subsystem requires access to canonical Python syntax tree nodes to evaluate and format statement structures.
- Comment placement and metadata tracking require associating comments with syntax tree nodes without duplicating trees or mutating AST elements.
- Standardizing on ruff_python_ast provides a shared AST type system across syntax manipulation passes in the codebase.

## Problem Statement

Formatting Python source code requires binding comments to AST nodes while formatting statement structures in isolation. Without adopting a canonical syntax tree library and an identity-based node reference mechanism, formatting routines would require deep-cloning syntax trees or maintaining fragmented AST definitions across formatting passes.

## Decision

- **R-E8C396EA-001** MUST: Comment association and node tracking routines MUST reference abstract syntax tree nodes through AnyNodeRef reference wrappers wrapped in pointer-identity equality keys rather than by cloning or performing structural value comparisons.

## Policy Block

In scope:

- Statement formatting implementations and AST traversal visitors.
- Comment association engines and node reference keying mechanisms.

Out of scope:

- Source parsing pipelines that construct the initial syntax tree from raw text.
- Lexical scanning and tokenization routines operating independently of AST nodes.

## Rationale

- Adopting ruff_python_ast as the canonical AST library avoids duplicating syntax tree representations across formatting and parsing subsystems.
- Utilizing AnyNodeRef with reference-identity hashing enables zero-copy comment tracking where separate instances of identical statements remain uniquely identifiable.
- Dedicated statement formatting trait implementations isolate formatting logic per AST node type.

## Consequences

Positive:

- Eliminates redundant syntax tree models by sharing canonical AST definitions across formatting passes.
- Enables zero-copy comment association using lightweight pointer-based node references.
- Provides modular and strongly typed formatting contracts for individual statement nodes.

Negative:

- Couples formatter traversal and comment mapping to the specific AST node definitions of the adopted library.
- Enforces strict pointer-identity semantics, meaning cloned AST nodes cannot be used interchangeably with original references in key maps.

## Alternatives

- Structural value hashing for AST comment association (rejected)
  Rejected because: Identical statements at distinct source locations produce hash collisions in comment mappings, causing misplaced comments.
  When valid: Valid only when deduplicating syntactically identical expressions in immutable expression caches.
- Internal formatter-specific AST definitions (rejected)
  Rejected because: Maintaining independent syntax trees inside the formatter introduces synchronization overhead and duplicates compiler data structures.
  When valid: Valid only when a formatting engine requires an explicitly mutable intermediate representation with proprietary syntax decorations.

## Risks

- Upstream breaking changes in ruff_python_ast node definitions could disrupt statement formatters.
  Mitigation: Inspect repository lock artifacts to pin the exact resolved version and validate statement visitors against AST test suites.
  Owner: engineering team
- Cloning AST nodes invalidates pointer-identity equality in comment mapping keys.
  Mitigation: Enforce borrow-only references and document identity semantics to prevent accidental cloning in node key derivation.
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
- Construct node keys for comment attachment and metadata tracking using AnyNodeRef pointer references rather than cloning syntax tree structures.
- Implement statement formatters as dedicated visitors consuming immutable references to ruff_python_ast statement nodes.

## Continuation Context

Verify commands:

- bash -c 'eval "${PROJECT_TEST_COMMAND:-echo \"Execute test suite discovered from repository manifest\"}"'
- bash -c 'eval "${PROJECT_LINT_COMMAND:-echo \"Execute linter discovered from repository manifest\"}"'

Accept when:

- All unit tests verifying AST node reference equality, hashing, and statement formatting pass without regressions.
- Static analysis confirms that statement formatting routines consume canonical AST definitions from the adopted library without duplicate data models.

## Enforcement

- Verified by: Automated unit and integration test suites verifying node reference equality, hashing, and statement formatting behavior.
- Verified by: Peer code review ensuring formatter routines consume canonical AST models rather than ad-hoc syntax representations.
- Violation handling: Rejection of pull requests that duplicate AST node representations or introduce value-based equality keys for node comment mapping.
- Violation handling: Build failure on regressions in AST node reference equality or formatting verification tests.
- Exception process: Architectural review and consensus are required before introducing alternative AST structures or non-standard reference key strategies.
