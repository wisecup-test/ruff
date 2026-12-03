---
version: 2
name: 3f0f855b-7a21-484f-b227-37a93b7ae8ff-ruff-python-ast-ast-query-module-for-ide-node-resolution-before-introducing-modifying-dependencies-ruff-python
description: "ruff_python_ast AST Query Module for IDE Node Resolution: Before Introducing Modifying Dependencies Ruff Python"
metadata:
  actual:
    adr_id: 3f0f855b-7a21-484f-b227-37a93b7ae8ff
    status: accepted
    candidate_group_id: 659f1627-18ee-4dec-94cc-072bdcdb5952
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# ruff_python_ast AST Query Module for IDE Node Resolution: Before Introducing Modifying Dependencies Ruff Python

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_ide`

Applies to:
- `src/**`

## Context

- IDE features such as selection range navigation and diagnostic-guided code actions require locating the exact syntactic construct enclosing a given cursor offset or text span.
- Implementing custom AST walking or ad-hoc range containment logic across individual IDE modules leads to duplicated traversal routines and inconsistent boundary calculations.
- The codebase adopts the ruff_python_ast module and its covering_node query utility to standardize syntax tree navigation across IDE language services.

## Problem Statement

Editor features operating on source code must accurately locate the smallest enclosing syntax construct for a given cursor position or selection range. Without a unified traversal abstraction, each IDE capability risks implementing divergent AST inspection mechanisms, causing inconsistent behavior on complex Python structures like nested comprehensions, decorator chains, and multi-line expressions.

## Decision

- **R-3F0F855B-001** MUST: Before introducing or modifying dependencies on ruff_python_ast, developers MUST discover the repository dependency manifest and lock artifact to inspect and verify the exact resolved version.

## Policy Block

In scope:

- Implementation of IDE language services including selection range expansion and code action targeting.
- Modules requiring mapping from source text offsets or ranges to syntax tree elements.

Out of scope:

- Low-level lexical tokenization that does not require full syntax tree representations.
- Formatting passes that operate purely on trivia or raw character streams.

## Rationale

- Adopting ruff_python_ast covering_node provides a centralized, tested algorithm for finding the most specific syntax node covering a given text range.
- Using a single AST query utility across code actions and selection range features guarantees consistent node hierarchy interpretation across IDE operations.
- Direct integration with AnyNodeRef enables downstream feature code to inspect parent-child relationships and node kinds uniformly.

## Consequences

Positive:

- Consistent syntactic selection boundaries across all IDE capabilities and language server operations.
- Elimination of redundant AST traversal implementations across feature modules.
- Direct interoperability with compiler database cached parse tree representations.

Negative:

- Direct coupling of IDE feature implementations to the specific syntax node types defined in the AST library.
- Modifications to syntax node hierarchy definitions require synchronized updates to IDE pattern-matching logic.

## Alternatives

- Implement custom AST traversal visitor passes within each individual IDE feature module. (rejected)
  Rejected because: Duplicates syntax tree walking logic, increases maintenance burden, and introduces inconsistent boundary resolution across different editor capabilities.
  When valid: When a specialized non-hierarchical query cannot be expressed via covering node traversal.
- Rely on lexical token streams or regular expression matching to infer source element boundaries. (rejected)
  Rejected because: Lacks syntactic awareness and fails reliably on nested constructs such as lambdas, comprehensions, and multiline expressions.
  When valid: When performing lightweight syntax highlighting without full semantic awareness.

## Risks

- Upstream AST structural changes in the syntax library may alter covering node identification for edge cases.
  Mitigation: Maintain snapshot tests covering nested expressions, comments, and line continuations to detect subtle traversal regressions.
  Owner: Language tooling team
- Performance degradation on large source files during repeated covering node queries.
  Mitigation: Rely on cached parsed module instances from the compiler database and terminate covering node traversal at the innermost target node.
  Owner: Language tooling team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When resolving cursor positions to enclosing syntax elements, query the parsed module using covering_node and handle coordinates that fall between discrete token boundaries.
- Integrate syntax node resolution with the compiler database abstraction to retrieve cached parse trees rather than parsing source strings repeatedly.

## Continuation Context

Verify commands:

- Discover the workspace test runner from repository build manifests and execute the test suite covering IDE features and syntax range queries.
- Execute the repository code quality verification script to ensure AST query call sites comply with codebase conventions.

Accept when:

- Syntax query tests for selection range and code action features pass against the parsed AST representation without regressions.
- All IDE feature modules resolve source positions to syntax tree nodes using the centralized AST query function.

## Enforcement

- Verified by: Automated snapshot test suites validating syntax node resolution across diverse source code constructs.
- Verified by: Peer code review verifying that IDE features rely on covering_node rather than custom AST traversal passes.
- Violation handling: Pull requests introducing independent AST search loops for position resolution will be blocked during code review.
- Violation handling: Violations discovered in existing modules will be refactored to use the centralized covering_node utility.
- Exception process: Exceptions for non-hierarchical or specialized syntax searches require approval from the language tooling maintainers and documented rationale.
