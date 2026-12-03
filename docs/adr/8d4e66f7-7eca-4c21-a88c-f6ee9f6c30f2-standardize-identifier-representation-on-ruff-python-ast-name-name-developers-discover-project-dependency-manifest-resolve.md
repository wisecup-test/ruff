---
version: 2
name: 8d4e66f7-7eca-4c21-a88c-f6ee9f6c30f2-standardize-identifier-representation-on-ruff-python-ast-name-name-developers-discover-project-dependency-manifest-resolve
description: "Standardize Identifier Representation on ruff_python_ast::name::Name: Developers Discover Project Dependency Manifest Resolve"
metadata:
  actual:
    adr_id: 8d4e66f7-7eca-4c21-a88c-f6ee9f6c30f2
    status: accepted
    candidate_group_id: 14198e6d-242b-423e-863d-7a9c52e9b6e9
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/parser/**
---

# Standardize Identifier Representation on ruff_python_ast::name::Name: Developers Discover Project Dependency Manifest Resolve

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_parser`

Applies to:
- `src/parser/**`

## Context

- The parser subsystem constructs abstract syntax trees from token streams across statements, expressions, patterns, and error recovery paths.
- Multiple parsing components require a consistent representation of identifier names that aligns with downstream semantic analysis and linting passes.
- Without a standardized identifier type, parsing routines risk fragmenting around varied string representations, increasing memory allocation and conversion overhead.

## Problem Statement

Parsing language constructs across multiple syntax modules requires a unified, memory-efficient representation for identifiers and bindings. Using disparate string structures across recovery, expression, pattern, and statement parsing creates semantic drift, complicates abstract syntax tree verification, and forces redundant type conversions across compiler subsystems.

## Decision

- **R-8D4E66F7-001** MUST: Developers MUST discover the project dependency manifest and resolve the exact locked version of internal and external dependencies through the repository lock artifact before implementing AST identifier structures.

## Policy Block

In scope:

- Syntax parsing and abstract syntax tree construction logic for language identifiers, bindings, and expressions.
- Error recovery mechanisms that generate or repair syntax tree identifier nodes.

Out of scope:

- Lexer token stream generation prior to identifier token categorization.
- Non-identifier literal expression parsing.

## Rationale

- Evidence demonstrates ruff_python_ast::name::Name is consistently imported and instantiated across all parser modules, reflecting an architectural consensus on identifier representation.
- Encapsulating identifier naming in a shared AST domain model ensures downstream compiler passes receive uniform, strongly typed nodes.
- Centralizing name representations in the dedicated AST module minimizes redundant heap allocations and aligns parsing with internal data modeling conventions.

## Consequences

Positive:

- Enforces strict type safety and semantic uniformity for identifier references across all parser modules.
- Eliminates redundant conversions between raw token strings and abstract syntax tree identifier structures.
- Simplifies downstream compiler and linter consumption by exposing an established, consistent AST node interface.

Negative:

- Creates a direct compile-time coupling between the parsing crate and the shared AST data structures module.
- Restricts parser flexibility by requiring all identifier-producing routines to conform to the shared name type contract.

## Alternatives

- Represent identifiers as raw heap-allocated strings throughout the parser subsystem (rejected)
  Rejected because: Lacks domain-specific validation, increases memory allocation overhead, and necessitates conversion layers at the boundary of every downstream abstract syntax tree consumer.
  When valid: In initial prototyping phases where abstract syntax tree type definitions have not yet stabilized.
- Define localized identifier wrappers specific to each parser module (rejected)
  Rejected because: Introduces type fragmentation and forces translation layers between individual parser components and core abstract syntax tree definitions.
  When valid: When parsing isolated auxiliary syntax formats that do not integrate into the primary syntax tree.

## Risks

- Changes to the shared AST name definition can trigger widespread compilation adjustments across all parser routines.
  Mitigation: Treat the shared name abstraction as a stable boundary interface governed by shared type contracts and comprehensive integration tests.
  Owner: Parser Engineering Team
- Synthetic name creation during syntax recovery could mask lexical anomalies if unvalidated.
  Mitigation: Constrain synthetic name generation to dedicated error recovery helper functions that record parse diagnostics.
  Owner: Compiler Quality Assurance Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Ensure parser constructors invoke the canonical name initialization routines rather than manual struct field instantiation.
- Coordinate name interning or string conversion routines with the memory management patterns established in the shared AST crate.

## Continuation Context

Verify commands:

- Discover and execute the repository unit testing suite targeting parser modules to confirm AST name construction.
- Discover and run the project code quality and type verification checks to validate adherence to shared AST name interfaces.

Accept when:

- All unit and integration tests across syntax parsing modules pass successfully without type mismatch or compilation warnings.
- Every AST node containing an identifier resolves to ruff_python_ast::name::Name across all supported syntax constructs.

## Enforcement

- Verified by: Automated continuous integration pipeline running full test and lint suites across all parser components.
- Verified by: Architectural review during pull request evaluation preventing raw string identifiers in AST structures.
- Violation handling: Pull requests introducing raw string identifiers or non-standard identifier types in parser AST definitions will be blocked.
- Exception process: Architectural exceptions require formal review and approval by compiler maintainers, documented in an architectural change ticket.
