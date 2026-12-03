---
version: 2
name: 94dfb34e-4853-4396-86f1-f778a15a22a8-ruff-formatter-public-ast-formatting-contracts-before-implementing-updating-formatting-contracts-dependent
description: "ruff_formatter Public AST Formatting Contracts: Before Implementing Updating Formatting Contracts Dependent"
metadata:
  actual:
    adr_id: 94dfb34e-4853-4396-86f1-f778a15a22a8
    status: accepted
    candidate_group_id: b8158507-baaa-4c6e-9c92-6b9a854420f0
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - generate.py
      - src/**
---

# ruff_formatter Public AST Formatting Contracts: Before Implementing Updating Formatting Contracts Dependent

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `generate.py`
- `src/**`

## Context

- The codebase implements formatting for a comprehensive abstract syntax tree containing statements, expressions, patterns, and type definitions.
- Formatting implementations must present uniform public contracts across diverse syntax nodes while preserving composability and encapsulation.
- Adopting standardized formatter contracts ensures that printer dispatch, layout management, and comment placement remain consistent throughout the entire formatter architecture.

## Problem Statement

Without a standardized contract architecture for syntax formatting, independent syntax nodes risk exposing divergent interfaces, inconsistent configuration handling, and fragmented layout management, which impedes cohesive formatter composition and maintenance.

## Decision

- **R-94DFB34E-001** MUST: Before implementing or updating formatting contracts dependent on external formatting libraries, developers MUST inspect the repository lock artifact to verify the exact resolved dependency version against published documentation.

## Policy Block

In scope:

- Public formatting contracts and structs designed for abstract syntax tree node formatting.
- Formatter rule definitions exposing configuration and layout mechanisms across syntax modules.

Out of scope:

- Internal private helper routines and low-level token inspection utilities not exposed across module boundaries.
- Non-formatting operations such as AST parsing, semantic analysis, and linter diagnostic generation.

## Rationale

- The detected pattern across 107 modules demonstrates a systematic decision to expose dedicated public formatting contract structs that implement standardized traits.
- Utilizing standardized formatting contracts ensures that comment placement, line expansion, and source mapping remain unified across diverse syntax constructs.
- Encapsulating node formatting within public contract structures simplifies unit testing and facilitates independent rule evolution.

## Consequences

Positive:

- Consistent and uniform public API surface across all abstract syntax tree formatting components.
- Granular composability allowing individual syntax construct formatting rules to be invoked and configured independently.
- Standardized error handling and IR emission flow via unified result types.

Negative:

- Increased structural ceremony requiring dedicated formatting contract structs and trait implementations per AST node.
- Coupling of syntax node formatting modules to the contract boundaries and lifecycle of the underlying formatting framework.

## Alternatives

- Monolithic Visitor Pattern Formatting Dispatch (rejected)
  Rejected because: Centralizing all AST node formatting within a monolithic visitor violates modularity, increases merge conflicts across syntax rules, and prevents localized rule configuration.
  When valid: Valid only in minimal compilers with small, immutable AST structures that do not support fine-grained formatting configurations.
- Ad-hoc String Emission Functions (rejected)
  Rejected because: Ad-hoc string formatting lacks standardized IR-level layout control, comment tracking, and uniform error semantics provided by structured formatting contracts.
  When valid: Valid only in simple code generation utilities where layout engine features such as line-wrapping and source mapping are unnecessary.

## Risks

- Upstream updates to formatting traits may cause widespread interface breakage across dozens of node formatting implementations.
  Mitigation: Establish automated contract linting in continuous integration to catch breaking changes in public formatting signatures before merging.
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
- Implement formatting structs with public visibility for each distinct AST node to ensure predictable contract exposure.
- Encapsulate formatting parameters within options types when supporting alternative formatting configurations across syntax boundaries.

## Continuation Context

Verify commands:

- derive_build_tool_from_manifest && execute_project_test_suite
- derive_linter_from_manifest && execute_public_api_verification

Accept when:

- All public formatting contracts compile and conform to the standardized formatter contract interfaces without public API breakage.
- Project test and contract validation suites pass cleanly across all formatting modules.

## Enforcement

- Verified by: Automated public API linting and symbol visibility analysis in continuous integration pipelines.
- Verified by: Compiler type checking enforcing trait implementation signatures for formatting contracts.
- Violation handling: Pull requests introducing unapproved public formatting signatures or bypassing standardized traits fail CI verification.
- Violation handling: Non-conforming implementations must be refactored to implement the approved formatting contract structures.
- Exception process: Submit an architectural variance request outlining why a syntax node cannot adhere to standard formatting contracts.
- Exception process: Obtain formal review and approval from architectural code owners prior to merging non-conforming contracts.
