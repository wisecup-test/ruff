---
version: 2
name: de8a888f-3820-4050-8a63-a6b5ab057bb3-adoption-of-ruff-python-ast-for-semantic-ast-representation-and-syntax-traversal-language-intelligence-syntax-analysis-components-adopt
description: "Adoption of ruff_python_ast for Semantic AST Representation and Syntax Traversal: Language Intelligence Syntax Analysis Components Adopt"
metadata:
  actual:
    adr_id: de8a888f-3820-4050-8a63-a6b5ab057bb3
    status: accepted
    candidate_group_id: 5974bcec-5602-4852-b6a0-161247e6e092
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of ruff_python_ast for Semantic AST Representation and Syntax Traversal: Language Intelligence Syntax Analysis Components Adopt

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_ide`

Applies to:
- `src/**`

## Context

- IDE features such as call hierarchy resolution and reference finding require detailed AST traversal and token boundary inspection.
- Directly relying on a standardized AST representation prevents disparate syntax models from drifting across static analysis and language intelligence subsystems.
- Consistent tokenization and node identification via ruff_python_ast enables uniform handling of identifier boundaries, special method names, and nested expressions.

## Problem Statement

IDE language services require precise syntactic and lexical inspection to identify call sites, resolve references, and construct call hierarchies. Without a shared, strongly-typed AST and token representation library, disparate modules risk implementing divergent parsing, token slicing, and AST traversal logic, leading to inconsistent behavior and duplicated maintenance effort.

## Decision

- **R-DE8A888F-001** MUST: All language intelligence and syntax analysis components MUST adopt ruff_python_ast as the canonical abstract syntax tree and token representation library for node traversal, identifier analysis, and lexical boundary verification.

## Policy Block

In scope:

- Syntax analysis and AST traversal within IDE feature components
- Call hierarchy construction, reference resolution, and navigation queries requiring AST inspection
- Token-level boundary detection and identifier matching across source files

Out of scope:

- Dynamic runtime evaluation outside static analysis
- Components interfacing with foreign language grammars not supported by ruff_python_ast

## Rationale

- Standardizing on ruff_python_ast ensures all static analysis and IDE modules share an identical AST definition and lexical model.
- Utilizing CoveringNode, Tokens, and Name eliminates redundant parser implementations and prevents subtle divergence in offset calculations.
- Evidence across call hierarchy and reference resolution demonstrates consistent reliance on ruff_python_ast primitives for language intelligence queries.

## Consequences

Positive:

- Uniform AST and token representation across compiler passes and IDE navigation features.
- Reduced maintenance overhead by sharing core AST helpers and token models.
- Accurate source offset and identifier resolution backed by strongly-typed AST nodes.

Negative:

- IDE feature modules become coupled to the schema and breaking changes of ruff_python_ast.
- Upstream AST changes necessitate synchronized refactoring across consumer components.

## Alternatives

- Custom In-House AST and Token Representation (rejected)
  Rejected because: Maintaining a bespoke AST and token data model duplicates parser maintenance overhead and introduces divergence risk against the core parser.
  When valid: When parsing non-standard or experimental Python dialects unsupported by the shared parser library.
- Generic Untyped Syntax Tree Representation (rejected)
  Rejected because: Untyped trees eliminate compile-time guarantees on AST variant structures and increase runtime navigation errors in IDE queries.
  When valid: When building language-agnostic syntax formatters or universal tree tools.

## Risks

- Upstream AST schema changes in ruff_python_ast may require cascading updates across all IDE query features.
  Mitigation: Encapsulate AST queries behind semantic helper models and run comprehensive integration test suites across the project workspace.
  Owner: Engineering Team
- Tight coupling to token data structures could increase memory usage during broad cross-file index traversals.
  Mitigation: Ensure lexical tokens are queried lazily and discarded after resolving target identifiers.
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
- When traversing AST hierarchies for cursor queries, obtain the root parsed module from the database and pass the covering node helper the targeted source offset.
- Use semantic model abstractions over raw AST tokens whenever scope resolution or import alias tracking is required.

## Continuation Context

Verify commands:

- Discover and run the project static analysis and test suite using the project build system.
- Execute the workspace test runner to validate snapshot regression tests across syntax and IDE modules.

Accept when:

- All IDE queries utilizing ruff_python_ast compile cleanly with zero type errors across the workspace.
- All snapshot and unit tests for call hierarchy and reference resolution pass without regression.

## Enforcement

- Verified by: Automated test suites and static analysis in continuous integration pipelines
- Verified by: Peer review verification on pull requests modifying syntax traversal or IDE query logic
- Violation handling: Continuous integration failures block merging of code introducing custom AST parsing or unapproved token representations
- Violation handling: Reviewers request refactoring to adhere to ruff_python_ast APIs during code review
- Exception process: Exceptions require architecture team review and documented justification for why ruff_python_ast primitives cannot satisfy requirements.
