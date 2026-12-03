---
version: 2
name: 91af02cb-91ad-4ef5-875b-8c3558c6c07e-adopt-stringlikeextensions-module-for-formatter-ast-node-inspection-ast-formatting-implementations-that-evaluate-lay
description: "Adopt StringLikeExtensions Module for Formatter AST Node Inspection: Ast Formatting Implementations That Evaluate Lay"
metadata:
  actual:
    adr_id: 91af02cb-91ad-4ef5-875b-8c3558c6c07e
    status: accepted
    candidate_group_id: 2e8de913-10f7-451b-ab47-e409c1895f95
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
      - src/other/**
      - src/statement/**
---

# Adopt StringLikeExtensions Module for Formatter AST Node Inspection: Ast Formatting Implementations That Evaluate Lay

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/expression/**`
- `src/other/**`
- `src/statement/**`

## Context

- Code formatting engines require specialized layout and line-breaking decisions when handling expressions and statements containing string-like constructs.
- Different syntax constructs such as binary operations, comparisons, assignments, and argument lists frequently interact with string-like nodes that share common layout characteristics.
- Formatting modules implement dedicated formatting traits and derive macro contracts to structure formatting logic across abstract syntax tree nodes.

## Problem Statement

Formatting rules for expressions, statements, and arguments that handle strings or string-like variants require complex layout heuristics such as hugging, parenthesization, and multi-line wrapping. Implementing ad-hoc inspection and string-detection logic in each individual formatting rule leads to logic duplication, inconsistent formatting behaviors, and maintenance overhead when syntax rules evolve.

## Decision

- **R-91AF02CB-001** MUST: AST formatting implementations that evaluate or lay out syntax nodes possessing string-like behavior MUST query those capabilities through the StringLikeExtensions interface rather than directly inspecting node variants.

## Policy Block

In scope:

- Syntax formatting modules responsible for rendering expressions, statements, and argument lists that can contain or operate on string-like constructs.
- AST node formatting implementations requiring layout decisions based on string properties, delimiters, or interpolation boundaries.

Out of scope:

- Syntax formatting modules dealing strictly with non-string tokens and constructs where string characteristics are absent.
- Lexer and tokenization stages operating prior to AST construction.

## Rationale

- Evidence demonstrates consistent adoption of StringLikeExtensions across multiple distinct formatting modules, confirming an architectural pattern of centralizing string property queries.
- Extracting string-like behavior into an extension trait decouples formatting layout heuristics from concrete AST representations while providing uniform inspection capabilities across nodes.
- Consolidating string inspection logic prevents layout drift and ensures that changes to string handling rules apply uniformly across binary operations, comparisons, assignments, and calls.

## Consequences

Positive:

- Centralizes string-like property queries, ensuring uniform layout decisions across diverse syntax constructs.
- Prevents duplication of string-inspection heuristics across expression, statement, and argument formatters.
- Maintains a clean separation between raw syntax node data models and formatting layout logic.

Negative:

- Introduces a coupling between individual formatting implementations and the shared extension trait module.
- Modifications to the shared extension interface can trigger widespread recompilation and review across dependent formatting modules.

## Alternatives

- Ad-hoc pattern matching on AST node variants within individual formatting modules (rejected)
  Rejected because: Duplicating variant matching and string characteristic checks across multiple formatter modules leads to inconsistent line-breaking and layout drift.
  When valid: Only when a syntax node has unique string semantics that share no properties with any other syntax structure.
- Embedding formatting-specific layout methods directly into core AST syntax node definitions (rejected)
  Rejected because: Pollutes the syntax tree representation with presentation-layer formatting concerns and violates the boundary between AST definition and code formatting.
  When valid: When the abstract syntax tree representation is strictly private and coupled to a single formatting pipeline.

## Risks

- Changes to the shared extension trait could necessitate updates across multiple formatting modules.
  Mitigation: Design extension trait methods with stable default implementations and cohesive behavioral contracts.
  Owner: Engineering team
- Over-generalizing string-like traits could obscure domain-specific differences between literal strings and interpolated strings.
  Mitigation: Retain dedicated layout types for specialized string kinds while delegating common classification queries to the extension interface.
  Owner: Engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Formatters should implement formatting contracts by delegating node classification to the shared extension trait, ensuring consistent handling of string-like layout decisions.
- When introducing new expression or statement formatters that handle string-like elements, consume the shared extension methods rather than re-implementing delimiter and layout inspection.

## Continuation Context

Verify commands:

- Discover the repository build script and run static analysis checks across formatting modules.
- Discover the test runner from project metadata and execute formatter test suites to confirm consistent formatting output.

Accept when:

- All formatting test suites execute successfully without formatting regressions or layout discrepancies.
- Static verification and contract checks confirm that string-like AST inspections route through the designated extension trait.

## Enforcement

- Verified by: Continuous integration pipelines executing automated static analysis and test suite verification.
- Verified by: Peer code review verifying that new formatting implementations consume shared extension contracts.
- Violation handling: Pull requests introducing duplicate string inspection or bypassing the shared extension trait are blocked during review until refactored.
- Exception process: Exceptions require architectural review and approval by the engine maintainers, documented alongside the rationale for bypassing shared string-like abstractions.
