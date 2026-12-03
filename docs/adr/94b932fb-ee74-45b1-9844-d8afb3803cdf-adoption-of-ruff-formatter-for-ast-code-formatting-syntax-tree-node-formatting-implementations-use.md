---
version: 2
name: 94b932fb-ee74-45b1-9844-d8afb3803cdf-adoption-of-ruff-formatter-for-ast-code-formatting-syntax-tree-node-formatting-implementations-use
description: "Adoption of ruff_formatter for AST Code Formatting: Syntax Tree Node Formatting Implementations Use"
metadata:
  actual:
    adr_id: 94b932fb-ee74-45b1-9844-d8afb3803cdf
    status: accepted
    candidate_group_id: 304edb2e-6c6f-4b11-81c9-6cbb1bf4d454
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/statement/**
      - src/type_param/**
---

# Adoption of ruff_formatter for AST Code Formatting: Syntax Tree Node Formatting Implementations Use

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/statement/**`
- `src/type_param/**`

## Context

- Abstract syntax tree formatting requires coordinated layout decisions, line wrapping, and parenthesization across diverse node structures.
- Manual string generation across syntax nodes leads to inconsistent indentation, brittle line break logic, and uncoordinated layout state.
- Syntax tree formatting implementations adopt ruff_formatter core primitives to establish a uniform formatting pipeline.

## Problem Statement

Formatting complex syntax tree structures requires deterministic layout coordination, parenthesization, and line-breaking behaviors that manual string concatenation cannot manage consistently.

## Decision

- **R-94B932FB-001** MUST: Syntax tree node formatting implementations MUST use ruff_formatter primitives, routing layout operations through ruff_formatter::write and returning ruff_formatter::FormatResult.

## Policy Block

In scope:

- All formatting modules responsible for transforming abstract syntax tree nodes into formatted text.

Out of scope:

- Syntax tree parsing, abstract syntax tree construction, and non-formatting semantic analysis.

## Rationale

- Evidence demonstrates consistent reliance on ruff_formatter::write and ruff_formatter::FormatResult across separate AST node formatting modules.
- Standardizing on ruff_formatter primitives provides predictable line-breaking and layout engine coordination across the formatting subsystem.
- Propagating ruff_formatter::FormatResult enables structured error handling across deeply nested syntax trees.

## Consequences

Positive:

- Ensures consistent code formatting, line breaks, and parenthesization logic across diverse AST nodes.
- Unifies error handling and formatting propagation through ruff_formatter::FormatResult.
- Enables composition of nested AST node formatters through standard ruff_formatter::write invocations.

Negative:

- Formatting logic depends directly on the core primitives and builder APIs of ruff_formatter.
- Increases cognitive overhead for contributors who must learn the formatting engine abstraction rather than emitting plain text.

## Alternatives

- Direct string buffer formatting and manual indentation calculation (rejected)
  Rejected because: Lacks centralized layout management, dynamic line-wrapping capabilities, and unified format result error propagation.
  When valid: Simple text generation tasks where layout calculations and line-breaking constraints are unnecessary.
- Ad-hoc formatting functions returning raw strings (rejected)
  Rejected because: Prevents composition across nested syntax tree nodes and fails to coordinate parenthesization or formatting state.
  When valid: Isolated leaf nodes with fixed, invariant string representations.

## Risks

- Tight coupling between AST node formatters and the internal implementation details of the formatting engine.
  Mitigation: Encapsulate formatting details behind public formatting contracts and helper traits to insulate node definitions from internal engine churn.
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
- Implement node-specific format structures that encapsulate formatting rules and integrate with ruff_formatter::write.
- Coordinate parenthesization and layout constraints by delegating layout calculations to the adopted formatting primitives rather than manual calculations.

## Continuation Context

Verify commands:

- Discover the project build and test runner from repository manifests and execute the test suite covering formatter modules.
- Discover the workspace static analysis and verification tasks to confirm all formatting contracts compile cleanly without warnings.

Accept when:

- All syntax tree node formatting routines compile and return ruff_formatter::FormatResult without bypassing ruff_formatter::write.
- Automated test suites discovered from the repository pass without formatting regressions or panics.

## Enforcement

- Verified by: Automated test suite execution verifying syntax tree formatting outputs.
- Verified by: Static analysis and peer review of pull requests touching formatting modules.
- Violation handling: Formatting implementations that bypass ruff_formatter::write or avoid ruff_formatter::FormatResult will be flagged during code review.
- Violation handling: Automated test failures caused by non-compliant formatting output block pull request merges.
- Exception process: Submit an architectural exception request detailing why ruff_formatter primitives cannot accommodate the specific formatting requirement.
- Exception process: Obtain approval from the code formatting domain maintainers before introducing alternative formatting mechanisms.
