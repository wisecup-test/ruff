---
version: 2
name: e81678be-0eee-4d18-814a-f8f4024e0596-ruff-python-ast-module-adoption-for-abstract-syntax-tree-and-token-representations-engineers-discover-repository-dependency-manifest-resolution
description: "ruff_python_ast Module Adoption for Abstract Syntax Tree and Token Representations: Engineers Discover Repository Dependency Manifest Resolution"
metadata:
  actual:
    adr_id: e81678be-0eee-4d18-814a-f8f4024e0596
    status: accepted
    candidate_group_id: fd0b6d84-980d-4de4-89e0-0bbfca91d8fb
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# ruff_python_ast Module Adoption for Abstract Syntax Tree and Token Representations: Engineers Discover Repository Dependency Manifest Resolution

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_parser`

Applies to:
- `src/**`

## Context

- The syntax parser consists of multiple specialized subsystems responsible for lexical analysis, expression parsing, statement parsing, pattern matching, string interpolation, and syntax error generation.
- Downstream consumers require a single source of truth for syntax tree definitions and token classifications.
- Analysis across multiple parser subsystems demonstrates widespread consumption of TokenKind, Name, Suite, and PythonVersion from the shared ruff_python_ast module.

## Problem Statement

Syntax parsing and analysis pipelines require consistent, type-safe representations of language tokens, identifiers, syntax trees, and target versions. In the absence of a centralized domain module, individual parser components risk duplicating token classifications and AST structures, leading to impedance mismatches with downstream analysis tooling, maintenance friction, and synchronization bugs.

## Decision

- **R-E81678BE-001** MUST: Engineers MUST discover the repository dependency manifest and resolution lock artifact to establish the authoritative pinned version of the module before invoking or extending its types.

## Policy Block

In scope:

- All parsing modules, lexer components, syntax tree construction routines, and syntax error reporters within the syntax engine.

Out of scope:

- External non-syntax tooling, standalone build automation scripts, and documentation generation utilities.

## Rationale

- Centralizing token variants and syntax nodes within ruff_python_ast enables uniform downstream consumption across formatting, linting, and semantic analysis engines.
- Evidence across parsing, error, string processing, and token set modules demonstrates consistent reliance on TokenKind, Name, Suite, and PythonVersion, avoiding schema fragmentation.
- Decoupling syntax definitions from parser execution mechanics allows independent optimization of grammar parsing routines without altering public AST memory layouts.

## Consequences

Positive:

- Enforces a consistent AST model and token taxonomy across all parsing, lexing, and error-handling components.
- Simplifies downstream integrations by providing stable, reusable syntax tree constructs.
- Facilitates isolated testing of parser logic against standardized tree and token structures.

Negative:

- Couples parser modules tightly to the evolution and data layouts of ruff_python_ast.
- Schema modifications within the shared module necessitate coordinated updates across all dependent parser modules.

## Alternatives

- Locally Defined Parser Token and AST Representations (rejected)
  Rejected because: Defining grammar tokens and syntax nodes locally within the parser duplicates types, requiring continuous synchronization with downstream analysis subsystems and increasing translation overhead.
  When valid: Valid only in standalone, single-purpose parsers that do not export data to external compiler or linter pipelines.
- Dynamic String-Based Token Classification (rejected)
  Rejected because: Eliminates compile-time type safety for token kinds and induces significant runtime memory and performance penalties.
  When valid: Valid in dynamic scripting prototypes without static type validation.

## Risks

- AST schema changes in ruff_python_ast can break parsing routines and downstream AST consumers simultaneously.
  Mitigation: Enforce strict semantic versioning and run automated integration test suites across all dependent modules when updating AST definitions.
  Owner: compiler engineering team
- Circular dependency hazards between parser routines and AST evaluation logic.
  Mitigation: Maintain strict unidirectional dependency flows where parser modules depend on AST definitions but AST definitions never import parser internals.
  Owner: architecture engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Expose shared types through the module boundary and consume them across parser modules using explicit module imports rather than local redefinitions.
- Ensure token matching and parsing loops leverage TokenKind discriminants directly to maximize pattern matching efficiency and compiler optimization.

## Continuation Context

Verify commands:

- Discover the workspace verification script from repository manifests and execute unit and integration test suites.
- Discover and run static type checking and compilation verification routines across the parser and AST modules.
- Execute repository snapshot and regression test suites to verify syntax output consistency.

Accept when:

- All parser modules compile successfully against shared ruff_python_ast module types without local type aliasing or duplication.
- Automated snapshot and unit test suites across all parsing components pass with zero failures.
- The module dependency graph verifies strict unidirectional coupling from parser subsystems to the shared AST module.

## Enforcement

- Verified by: Continuous integration builds running test and lint checks across the workspace.
- Verified by: Pull request code reviews validating adherence to shared module types.
- Verified by: Automated dependency graph checks verifying unidirectional module imports.
- Violation handling: Pull requests introducing duplicate token definitions or local AST variants will fail automated review and be blocked from merging.
- Violation handling: Deviations require code remediation to align with ruff_python_ast types prior to review approval.
- Exception process: Exceptions for temporary experimental grammar features require architecture team approval documented in a tracking issue.
- Exception process: All granted exceptions must include a scheduled convergence plan to fold new constructs into ruff_python_ast.
