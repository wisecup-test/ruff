---
version: 2
name: e7e56b82-492a-4f79-a64c-f1fb27aab7ba-adoption-of-ruff-text-size-ranged-for-universal-source-range-positioning-developers-discover-project-dependency-manifest-inspect
description: "Adoption of ruff_text_size::Ranged for Universal Source Range Positioning: Developers Discover Project Dependency Manifest Inspect"
metadata:
  actual:
    adr_id: e7e56b82-492a-4f79-a64c-f1fb27aab7ba
    status: accepted
    candidate_group_id: ca27aae8-993c-46bd-bc3b-05a40567f369
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of ruff_text_size::Ranged for Universal Source Range Positioning: Developers Discover Project Dependency Manifest Inspect

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- Syntax linting engines require precise byte offset positions for AST nodes, tokens, and diagnostics to report violations and apply automated fixes.
- Directly coupling diagnostic rules to concrete internal offset fields of syntax nodes creates widespread fragility when parser representations evolve.
- Multiple independent rule implementations across the codebase require a uniform contract for source text range retrieval.

## Problem Statement

Without a unified abstraction for source text positioning, diagnostic rules and AST checkers risk implementing divergent coordinate tracking mechanisms, duplicating span calculation logic, and becoming tightly coupled to syntax tree node memory layouts.

## Decision

- **R-E7E56B82-001** MUST: Developers MUST discover the project dependency manifest and inspect the repository lock artifact to verify the exact resolved version of ruff_text_size before calling its public interfaces.

## Policy Block

In scope:

- Rule modules and checker components performing AST inspection, token analysis, or diagnostic violation reporting.
- Syntax node representations and diagnostic emission structures requiring source coordinate tracking.

Out of scope:

- Standalone CLI formatting utilities or configuration parsers that do not interact with source code abstract syntax trees.

## Rationale

- Static analysis confirms ruff_text_size::Ranged is imported across 163 rule files and expression checkers, establishing it as the standard span contract across the linting engine.
- A shared range trait decouples rule validation logic from the underlying storage representation of individual syntax tree nodes.
- Standardizing range retrieval on ruff_text_size eliminates inconsistent byte-offset calculations across disparate diagnostic rules.

## Consequences

Positive:

- Standardizes source position and span retrieval across all linting rule modules.
- Simplifies diagnostic violation creation by allowing direct extraction of text ranges from any syntax node implementing the trait.
- Decouples AST inspection logic from concrete syntax node layout and internal position representations.

Negative:

- Imposes a trait dependency across all rule crates and AST inspection structures.
- Requires syntax tree node abstractions to consistently implement the range interface.

## Alternatives

- Direct Field Access on AST Nodes (rejected)
  Rejected because: Exposing raw byte offset fields on syntax tree structures increases coupling and breaks encapsulation across linting rules whenever AST internals change.
  When valid: Small monolithic scripts where AST structures are stable and trait abstractions introduce unnecessary boilerplate.
- Line and Column Coordinate Tracking (rejected)
  Rejected because: Tracking line and column numbers throughout parsing and inspection introduces heavy computational overhead and complex re-indexing during automated code fixes.
  When valid: Language servers or simple linters where performance is secondary to immediate human-readable reporting.

## Risks

- Breaking API changes in the source range abstraction could cascade across hundreds of rule implementations.
  Mitigation: Encapsulate range manipulations behind trait methods and verify lock-file resolutions in automated validation suites.
  Owner: Core Linting Framework Team
- Non-standard AST wrapper structures might fail to implement the range interface, preventing diagnostic emission.
  Mitigation: Enforce trait conformance at compile time across all syntax tree nodes through automated type checking.
  Owner: Parser and AST Maintenance Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Discover the trait definitions for ruff_text_size::Ranged from the core workspace abstractions to understand available span querying methods.
- Implement ruff_text_size::Ranged on any new domain-specific AST wrapper or token container before integrating with AST checker inspection routines.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution script from repository manifests and run the test suite for all lint rule crates.
- Discover the static analysis validation task from repository configuration files to verify that all syntax tree node implementations satisfy range trait constraints.

Accept when:

- All diagnostic rules and checker modules compile without errors against ruff_text_size::Ranged.
- Workspace test suites for lint rules and diagnostic span reporters pass completely.

## Enforcement

- Verified by: Automated compilation and type-checking in continuous integration pipelines.
- Verified by: Code review checks verifying that rules utilize the standardized range trait rather than raw index arithmetic.
- Violation handling: Compile-time rejection when syntax elements do not satisfy trait bounds.
- Violation handling: Code review blockage requiring refactoring of manual offset calculations into standard range calls.
- Exception process: Formal review by the core framework maintainers for specialized modules requiring alternate coordinate systems.
