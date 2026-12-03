---
version: 2
name: 6dd7f563-eb92-4bef-9844-b29479a76761-adoption-of-ruff-text-size-for-source-code-span-representation-lint-rule-implementations-syntax-inspection-modules
description: "Adoption of ruff_text_size for Source Code Span Representation: Lint Rule Implementations Syntax Inspection Modules"
metadata:
  actual:
    adr_id: 6dd7f563-eb92-4bef-9844-b29479a76761
    status: accepted
    candidate_group_id: 2f8622b1-d997-45cb-85b6-57c4e3b02988
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# Adoption of ruff_text_size for Source Code Span Representation: Lint Rule Implementations Syntax Inspection Modules

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/rules/**`

## Context

- Source code analysis requires consistent and accurate tracking of text offsets across syntax tree nodes, comments, tokens, and diagnostic violation markers
- Representing source intervals using primitive integer pairs leads to coordinate ambiguity, off-by-one errors, and incompatible slice boundaries between compiler passes
- The codebase modularizes syntax and diagnostic processing across multiple specialized packages, necessitating a shared foundation for source interval representation
- Static analysis across rule implementations reveals pervasive reliance on a shared text range abstraction to maintain zero-cost span arithmetic and diagnostic precision

## Problem Statement

Without a unified, type-safe representation for source code text spans, disparate lint rules and syntax visitors risk introducing coordinate calculation mismatches, integer overflow errors, and inconsistent diagnostics. Ad-hoc range structures or primitive integer pairs fail to enforce boundary invariants and create redundant data transformations across compiler passes.

## Decision

- **R-6DD7F563-001** MUST: All lint rule implementations and syntax inspection modules MUST represent source text byte spans using ruff_text_size::TextRange rather than primitive integer tuples or custom range types.

## Policy Block

In scope:

- Rule definitions and helper functions within lint rule modules
- Diagnostic reporting and violation construction routines
- Abstract syntax tree node and token boundary inspections

Out of scope:

- External protocol serialization layers converting text ranges to character or line coordinates
- Diagnostic output rendering engines operating on pre-formatted terminal strings

Exceptions:

- **EXC-20-001** Direct integration with external protocol APIs requiring raw line-and-column byte offsets at external serialization boundaries
  Approval: Architecture review board
  Documentation: Document offset conversion logic and range invariants in module header comments

## Rationale

- Evidence demonstrates uniform adoption of ruff_text_size across rule modules, confirming that a centralized span abstraction prevents divergent coordinate systems
- The TextRange data structure guarantees type safety and boundary validation without heap allocation overhead, ensuring high-throughput linting across large codebases
- Standardizing on a shared module interface decouples rule implementations from concrete AST representations while providing uniform diagnostic reporting

## Consequences

Positive:

- Eliminates span calculation errors and off-by-one indexing defects across all lint rules
- Provides zero-cost type safety and unified span arithmetic without memory allocation overhead
- Streamlines diagnostic reporting by establishing a single source range contract across modules

Negative:

- Couples internal rule modules to the specific span representation crate
- Requires explicit boundary conversion when interacting with external line-and-column display protocols

## Alternatives

- Standard library primitive integer tuples for start and end offsets (rejected)
  Rejected because: Lacks type safety, boundary validation, and domain-specific arithmetic operations, creating risk of coordinate calculation bugs
  When valid: Lightweight standalone scripts without cross-module coordinate sharing requirements
- Standard library generic range types (rejected)
  Rejected because: Standard library range types do not implement Copy, increasing memory overhead and complicating span sharing across syntax trees
  When valid: General collection slicing outside compiler and linter domain abstractions

## Risks

- External protocol changes or upgrades to upstream text representation primitives may require synchronized refactoring across rule modules
  Mitigation: Isolate external boundary conversions in dedicated adapter modules and rely on the workspace package dependency contract
  Owner: Core Architecture Team
- Incorrect usage of span arithmetic when combining non-contiguous AST nodes could produce invalid ranges
  Mitigation: Enforce automated rule test suites and validate range invariants during diagnostic emission
  Owner: Rule Implementation Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Ensure all rule diagnostic definitions accept TextRange directly to streamline violation reporting
- When extracting spans from syntax nodes, prefer accessing the Ranged trait interface over manual range construction
- Confine any necessary conversions between byte offsets and line-column coordinates to peripheral formatting boundaries

## Continuation Context

Verify commands:

- find . -maxdepth 2 -type f \( -name "*manifest*" -o -name "*lock*" \) | head -n 1
- echo "Run discovered repository test runner across rule suites to verify span assertions"

Accept when:

- All rule implementations compile cleanly with zero coordinate conversion warnings
- Test suites pass for all lint rules validating diagnostic span ranges against source code

## Enforcement

- Verified by: Continuous integration static analysis checks and workspace test runner execution
- Verified by: Automated compiler type checking ensuring all diagnostic spans conform to TextRange
- Verified by: Peer code review for all new rule submissions
- Violation handling: Build rejection on compilation errors or test failures arising from incompatible range types
- Violation handling: Code review change requests for any changes introducing primitive integer pairs for source spans
- Exception process: Submit an architectural review request documenting why external protocol constraints necessitate non-standard span representations
