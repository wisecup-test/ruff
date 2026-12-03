---
version: 2
name: dd3e1f1f-8112-4cf5-aef7-9de34c9284c2-adoption-of-ruff-python-ast-anynoderef-for-heterogeneous-ast-node-referencing-modules-implementing-heterogeneous-syntax-node-formatting
description: "Adoption of ruff_python_ast::AnyNodeRef for Heterogeneous AST Node Referencing: Modules Implementing Heterogeneous Syntax Node Formatting"
metadata:
  actual:
    adr_id: dd3e1f1f-8112-4cf5-aef7-9de34c9284c2
    status: accepted
    candidate_group_id: 98ac7c83-2b12-4ed8-ab9d-f08093fee490
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Adoption of ruff_python_ast::AnyNodeRef for Heterogeneous AST Node Referencing: Modules Implementing Heterogeneous Syntax Node Formatting

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/**`

## Context

- Heterogeneous abstract syntax tree formatting routines and comment placement systems require a shared mechanism to reference, key, and inspect syntax nodes across varied syntactic categories without boxing or trait-object dynamic dispatch overhead.
- The codebase establishes ruff_python_ast::AnyNodeRef across expression formatting, pattern matching formatting, and comment handling modules to represent references to arbitrary AST nodes in a unified type.
- Syntax formatting passes, comment placement heuristics, and node equality checks rely on ruff_python_ast::AnyNodeRef to correlate comments with their corresponding syntax nodes and evaluate formatting layout boundaries.

## Problem Statement

Managing comment positioning, parenthesization logic, and layout decisions across distinct concrete AST node structures requires uniform node inspection and identity tracking. Using trait object dynamic dispatch introduces heap indirection and runtime overhead, while duplicating logic across dozens of concrete node types creates maintenance divergence across the formatting subsystem.

## Decision

- **R-DD3E1F1F-001** MUST: Modules implementing heterogeneous syntax node formatting, comment attachment, or node identity indexing MUST reference syntax nodes via ruff_python_ast::AnyNodeRef rather than dynamic trait objects or type-erased pointers.

## Policy Block

In scope:

- Formatting implementations and comment placement handlers within the syntax tree formatting subsystem.
- Modules performing cross-node identity comparison, trivia correlation, or generic enclosing-node queries.

Out of scope:

- Parser tokenization and initial concrete syntax tree construction before AST node allocation.
- External consumer interfaces exposing serialized formatting results or standalone text spans.

Exceptions:

- **EXC-20-001** A formatting routine operates strictly within the private fields of an isolated leaf node without interacting with comment placement or parent node context.
  Approval: Subsystem architecture review
  Documentation: Record the bypass rationale in the module documentation.

## Rationale

- The evidence demonstrates consistent adoption of ruff_python_ast::AnyNodeRef across 37 files covering pattern matching, expressions, and comment key infrastructure.
- Using an enumerated reference type avoids runtime dynamic dispatch and pointer indirection costs during high-throughput formatting passes.
- Standardizing on ruff_python_ast::AnyNodeRef allows the comment placement engine to index and associate trivia across all syntax variants using a single key structure.

## Consequences

Positive:

- Provides zero-allocation polymorphic referencing across all AST node structures.
- Unifies comment placement, trivia correlation, and node equality indexing under a single reference contract.
- Ensures exhaustive pattern matching when new syntax node variants are added to the grammar.

Negative:

- The central reference enum variant set must be updated whenever new AST nodes are introduced into the AST library.
- Conversion between concrete node references and ruff_python_ast::AnyNodeRef introduces boilerplate wrapping calls across formatting entry points.

## Alternatives

- Dynamic trait object dispatch using shared AST traits (rejected)
  Rejected because: Trait objects introduce vtable indirection and require either reference boxing or unsized reference management, impairing formatter throughput.
  When valid: In plugin-based architectures where external third parties register arbitrary node types unknown at compile time.
- Per-node-type duplicate comment and trivia placement systems (rejected)
  Rejected because: Duplicating comment association tables for every node type produces excessive code duplication and inconsistent trivia formatting rules.
  When valid: In minimal parsers containing only a small set of immutable syntax forms.

## Risks

- Enum growth in ruff_python_ast::AnyNodeRef can increase match expression code size across visitor passes.
  Mitigation: Structure dispatch functions using grouped pattern matching and shared helper extractors.
  Owner: Engineering Team
- Pointer identity discrepancies when comparing nodes created in synthetic transformations against parsed syntax nodes.
  Mitigation: Enforce explicit node key generation rules using dedicated equality wrappers.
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
- Construct ruff_python_ast::AnyNodeRef references through standard conversion traits implemented for concrete syntax node types.
- Use dedicated node equality keys to derive hashable identities from ruff_python_ast::AnyNodeRef when mapping comments to AST elements.

## Continuation Context

Verify commands:

- Discover the workspace build tool from repository manifests and run the test suite for the formatting and comment subsystems.
- Execute the repository static analysis and linting verification entry points to validate node reference usage compliance.

Accept when:

- All unit and integration tests across AST formatting and comment placement modules pass without regression.
- Comment mapping and node equality checks correctly resolve references for all supported syntax node variants.

## Enforcement

- Verified by: Continuous integration pipelines executing workspace compilation and test suites.
- Verified by: Code review verifying that cross-cutting node operations consume ruff_python_ast::AnyNodeRef.
- Violation handling: Pull requests introducing raw pointers or dynamic trait objects for AST node representation are blocked from merging.
- Violation handling: Violations identified during code review or automated checks require refactoring to use the standard node reference type.
- Exception process: Exceptions require review and approval from core subsystem maintainers with documented performance justification.
