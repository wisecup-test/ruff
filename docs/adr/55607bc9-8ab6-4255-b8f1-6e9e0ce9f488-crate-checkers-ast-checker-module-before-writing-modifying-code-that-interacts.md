---
version: 2
name: 55607bc9-8ab6-4255-b8f1-6e9e0ce9f488-crate-checkers-ast-checker-module-before-writing-modifying-code-that-interacts
description: "crate::checkers::ast::Checker Module: Before Writing Modifying Code That Interacts"
metadata:
  actual:
    adr_id: 55607bc9-8ab6-4255-b8f1-6e9e0ce9f488
    status: accepted
    candidate_group_id: 83221c62-911d-49b2-938d-374688a18eac
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# crate::checkers::ast::Checker Module: Before Writing Modifying Code That Interacts

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- Rule implementations across the analysis subsystem require access to semantic scope resolution, syntax tree node relationships, and diagnostic emission mechanisms.
- Directly coupling individual rule modules to raw syntax tree parsers or re-instantiating semantic models within each rule causes redundant work and inconsistent error reporting.
- The codebase centralizes AST analysis context by adopting the internal module crate::checkers::ast::Checker as the standard evaluation boundary for rule implementations.

## Problem Statement

Decentralized AST inspection and fragmented semantic model access across hundreds of lint rules lead to redundant tree traversals, inconsistent diagnostic location tracking, and tight coupling between rule business logic and parsing internals. Rule authors require a uniform, structured context module to query semantic bindings and dispatch violations without managing traversal lifecycle state.

## Decision

- **R-55607BC9-001** MUST: Before writing or modifying code that interacts with external dependencies supporting the checker module, the consumer MUST inspect the repository lock or resolution artifact to determine the exact resolved dependency version and verify that invoked APIs exist in that documentation.

## Policy Block

In scope:

- Rule implementation modules executing syntactic or semantic analysis on abstract syntax trees.
- Diagnostic reporting routines emitting violations during checker passes.

Out of scope:

- Standalone command-line interface entry points operating prior to syntax tree generation.
- Pure lexical tokenizers and formatting utilities that operate independently of semantic checker state.

## Rationale

- Evidence across 222 files demonstrates consistent integration of crate::checkers::ast::Checker, confirming that centralizing analysis context is the standard paradigm across rule components.
- Delegating semantic lookups and violation emission to crate::checkers::ast::Checker prevents redundant computation and ensures consistent diagnostic generation across independent lint rules.
- Enforcing uniform range extraction through ruff_text_size::Ranged guarantees precise source code span mapping across diverse AST node variants.

## Consequences

Positive:

- Decouples individual lint rules from the underlying parser lifecycle and traversal scheduling.
- Ensures unified semantic model caching and sharing across all active rule inspections within a pass.
- Standardizes violation reporting and source range attribution across the entire rule catalog.

Negative:

- Couples rule authoring signatures to the internal API surface of crate::checkers::ast::Checker.
- Requires threading checker context through nested helper functions and visitor dispatchers.

## Alternatives

- Independent AST visitor passes instantiated per individual lint rule (rejected)
  Rejected because: Independently traversing syntax trees in every rule introduces substantial processing overhead and duplicates semantic model calculation across rules.
  When valid: Valid only in standalone single-rule utilities operating outside of the batch analysis pipeline.
- Direct access to raw parser output tokens without a unified semantic context wrapper (rejected)
  Rejected because: Bypassing the semantic model prevents accurate symbol resolution, scope analysis, and type binding checks required by advanced rules.
  When valid: Valid only for lexical-only checks that do not require AST structure or scope awareness.

## Risks

- Changes to internal methods on crate::checkers::ast::Checker can cause widespread compilation failures across hundreds of consuming rule modules.
  Mitigation: Maintain stable accessor methods on the checker interface and encapsulate semantic model querying behind backward-compatible helper functions.
  Owner: engineering team
- Excessive state retention within the checker context could increase memory residency during large file processing.
  Mitigation: Design the checker context to manage ephemeral traversal state and release node-specific caches upon completion of scope inspection.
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
- Pass crate::checkers::ast::Checker references into rule evaluation functions to provide access to semantic models and violation reporting buffers.
- Extract diagnostic source spans by implementing or querying ruff_text_size::Ranged on target AST nodes before emitting violations.

## Continuation Context

Verify commands:

- Discover the workspace static analysis and test runner scripts from the project manifest and execute them against all rule components.
- Execute the repository verification suite to confirm that all rule modules pass type checking and conform to checker module integration contracts.

Accept when:

- All rule modules compile successfully and interface with crate::checkers::ast::Checker without unresolved references.
- All rule verification tests pass with accurate diagnostic span emission and semantic model resolution.

## Enforcement

- Verified by: Continuous integration static analysis pipelines executing verification suites on pull requests.
- Verified by: Peer code review validating adherence to the checker context pattern in new rule implementations.
- Violation handling: Pull requests introducing independent AST traversals or uncoordinated semantic model instantiations will be blocked from merging.
- Violation handling: Direct raw node parsing in rule modules will require refactoring to utilize crate::checkers::ast::Checker.
- Exception process: Architectural review and written approval from subsystem maintainers documenting the necessity for independent traversal.
