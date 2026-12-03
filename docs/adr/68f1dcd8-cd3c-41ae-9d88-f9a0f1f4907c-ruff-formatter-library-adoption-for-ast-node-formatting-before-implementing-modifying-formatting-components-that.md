---
version: 2
name: 68f1dcd8-cd3c-41ae-9d88-f9a0f1f4907c-ruff-formatter-library-adoption-for-ast-node-formatting-before-implementing-modifying-formatting-components-that
description: "ruff_formatter Library Adoption for AST Node Formatting: Before Implementing Modifying Formatting Components That"
metadata:
  actual:
    adr_id: 68f1dcd8-cd3c-41ae-9d88-f9a0f1f4907c
    status: accepted
    candidate_group_id: 7dfbb7cf-ead7-44b7-bb86-8ad84da5ae0f
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
      - src/pattern/**
---

# ruff_formatter Library Adoption for AST Node Formatting: Before Implementing Modifying Formatting Components That

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/expression/**`
- `src/pattern/**`

## Context

- Syntax tree node formatting requires generating consistent layout, spacing, and comment preservation across numerous syntactic constructs.
- AST formatting implementations must coordinate token emission, optional line breaks, and proper attachment of dangling comments.
- The ruff_formatter library provides centralized formatting primitives and output abstractions to standardize code emission across syntax constructs.

## Problem Statement

Formatting abstract syntax tree nodes requires consistent token layout, spacing, and comment preservation across dozens of distinct syntax constructs. Without a centralized formatting framework, individual AST node formatting logic risks divergent text emission, inconsistent whitespace handling, and lost or misplaced comments.

## Decision

- **R-68F1DCD8-001** MUST: Before implementing or modifying formatting components that depend on ruff_formatter or related workspace dependencies, consumers MUST inspect the repository lock artifact to verify the exact resolved dependency versions.

## Policy Block

In scope:

- All AST node formatting implementations within syntax formatting modules.
- Formatting logic handling expressions, patterns, and compound syntax tree elements.

Out of scope:

- Syntax parsing and abstract syntax tree construction modules.
- Command-line interface execution and file system discovery components.

## Rationale

- Centralizing output emission through ruff_formatter::write ensures consistent token layout and line-wrapping behaviors across all AST constructs.
- Using ruff_python_ast::AnyNodeRef establishes a uniform node reference model across diverse syntax representations.
- Explicitly formatting via crate::comments::dangling_comments prevents source comments situated between tokens from being dropped or misattributed.
- Employing ruff_formatter::FormatRuleWithOptions allows specialized node layout configurations without duplicating core formatting logic.

## Consequences

Positive:

- Guarantees deterministic layout, line breaking, and indentation semantics across expression and pattern formatters.
- Centralizes comment attachment logic via explicit dangling comment handling to prevent comment loss.
- Encapsulates node formatting rules into modular, independently testable structures.

Negative:

- Imposes boilerplate requiring explicit format struct declarations and formatting rule trait implementations for every syntax node.
- Increases developer cognitive overhead by requiring explicit comment placement handling across varied AST constructs.

## Alternatives

- Manual string concatenation and custom text emission routines per AST node (rejected)
  Rejected because: Results in divergent whitespace handling, brittle line wrapping, duplicated formatting logic, and frequent comment omissions.
  When valid: Isolated single-node diagnostic formatters with no complex layout or comment attachment requirements.
- Adopting a generic external formatting engine rather than ruff_formatter (rejected)
  Rejected because: Lacks deep structural integration with the internal AST node reference models and layout configuration systems.
  When valid: Generic text generation systems where specialized AST traversal and fine-grained comment placement are unnecessary.

## Risks

- Mishandling dangling comments in newly added node formatters leading to dropped comments in generated output.
  Mitigation: Enforce crate::comments::dangling_comments formatting in all node formatters and validate through automated syntax test suites.
  Owner: engineering team
- Dependency divergence between AST node definitions and formatting library abstractions.
  Mitigation: Verify repository lock artifacts and maintain synchronized workspace dependency definitions.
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
- Structure node formatters by defining format structs and implementing the formatting trait to sequence child tokens, delimiters, and comments.
- When formatting syntax constructs with configurable wrapping options, implement format rule trait options to encapsulate layout configurations.
- Ensure unattached comments within node boundaries are explicitly rendered via the dangling comments helper.

## Continuation Context

Verify commands:

- test -f "$(find . -maxdepth 2 -name '*lock*' -print -quit)" && echo 'Verification: Repository lock artifact confirmed'
- echo 'Discover the project build tool from repository configuration and execute formatting test suites'
- echo 'Discover the project build tool from repository configuration and execute code quality checks'

Accept when:

- The repository lock artifact is validated and dependency versions for formatting modules are verified.
- All test suites for syntax tree node formatting pass without errors or layout regressions.
- All AST node formatting implementations route output through ruff_formatter primitives and handle dangling comments.

## Enforcement

- Verified by: Automated test suites executing formatting passes across expression and pattern syntax tree nodes.
- Verified by: Peer code review verifying adherence to ruff_formatter abstractions and explicit dangling comment preservation.
- Violation handling: Pull requests implementing ad-hoc string formatting or omitting dangling comment handling are rejected during review and blocked by automated checks.
- Exception process: Exceptions to standard formatting rules require written architectural rationale and explicit sign-off from the compiler and formatting engineering leads.
