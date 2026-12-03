---
version: 2
name: 974656d6-13b3-4e94-8785-b35a71845206-adoption-of-ruff-python-ast-token-tokens-for-lexical-syntax-inspection-before-implementing-modifying-components-that-integrate
description: "Adoption of ruff_python_ast::token::Tokens for Lexical Syntax Inspection: Before Implementing Modifying Components That Integrate"
metadata:
  actual:
    adr_id: 974656d6-13b3-4e94-8785-b35a71845206
    status: accepted
    candidate_group_id: 7bfecd25-48ed-444c-8396-81570ba69767
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/importer/**
      - src/rules/**
---

# Adoption of ruff_python_ast::token::Tokens for Lexical Syntax Inspection: Before Implementing Modifying Components That Integrate

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/importer/**`
- `src/rules/**`

## Context

- Source code linting and automated fixes require both high-level semantic AST nodes and low-level lexical token streams to accurately position edits and preserve comments.
- Multiple linting rules and code-generation modules across the workspace require direct access to token sequences for tasks such as import reorganization, keyword argument validation, and indentation styling.
- Adopting ruff_python_ast::token::Tokens establishes a standardized lexical token abstraction across rules, eliminating divergent token access strategies.

## Problem Statement

Abstract syntax tree representations deliberately omit lexical trivia, comments, and explicit token delimiters, making reliable source-to-source transformations and trivia-aware diagnostics impossible without synchronized token streams. Without a unified token representation abstraction, rule modules risk reimplementing token traversal or failing to preserve user formatting and comments during automated edits.

## Decision

- **R-974656D6-001** MUST: Before implementing or modifying components that integrate with versioned library dependencies, developers MUST discover the dependency manifest and authoritative resolution lock artifact to verify the exact resolved version.

## Policy Block

In scope:

- Linter rules and import-management modules performing source-level token inspection and code rewriting.
- AST analysis components requiring alignment between abstract syntax nodes and lexical trivia.

Out of scope:

- Pure semantic analysis modules that operate strictly on semantic models without inspecting token streams or trivia.
- External integration boundaries that do not process Python syntax tokens.

Exceptions:

- **EXC-20-001** High-level rules determine diagnostic presence solely through abstract syntax structure without source modifications or trivia inspection
  Approval: Architectural review by rule engine maintainers
  Documentation: Document within module comments why token inspection is omitted

## Rationale

- Adopting ruff_python_ast::token::Tokens across linter rules guarantees uniform access to token boundaries and lexical trivia across disparate rule implementations.
- Evidence demonstrates consistent usage of ruff_python_ast::token::Tokens alongside coordinate stylers and ranged indexing across multiple modules, establishing standard patterns for source refactoring.
- Centralizing token data structures within the shared AST module prevents divergent token management across independent linting passes.

## Consequences

Positive:

- Ensures uniform access to lexical tokens, whitespace, and comments across all rule implementations.
- Facilitates safe and syntactically precise automated fixes without corrupting source trivia.
- Minimizes tokenization overhead by sharing standard token containers across transformation passes.

Negative:

- Increases coupling of linter rules to the internal token container structure and memory layout.
- Requires rule authors to coordinate token iteration alongside abstract syntax tree traversal.

## Alternatives

- Independent tokenization per rule module (rejected)
  Rejected because: Re-tokenizing source code within individual rules duplicates parsing overhead and risks inconsistencies between AST node ranges and token offsets.
  When valid: When implementing isolated rules in a decoupled plugin architecture lacking a shared token cache.
- AST-only inspection without lexical token representations (rejected)
  Rejected because: Pure AST nodes discard trivia and comments, making safe automated code modifications and whitespace-sensitive diagnostics impossible.
  When valid: When rule logic performs pure error reporting without offering automated fixes or trivia-dependent inspection.

## Risks

- Upstream changes to token representation could require sweeping updates across rule implementations relying on ruff_python_ast::token::Tokens.
  Mitigation: Expose stable helper methods and iterator interfaces on token collections to encapsulate internal structure changes.
  Owner: Compiler and Linter Engineering Team
- Unnecessary retention of token streams in memory could increase memory footprint during batch analysis.
  Mitigation: Maintain token sequences lazily or scope their lifetimes strictly to the active file linting pass.
  Owner: Performance Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When implementing rules that produce source edits, query the token container for adjacent comments and whitespace before constructing text replacements.
- Coordinate token range queries with source locator utilities to translate token offsets into diagnostics consistently.

## Continuation Context

Verify commands:

- Discover and run the project verification suite to validate that rule modules compile and pass syntax tree assertions.
- Execute repository lint and formatting test fixtures to ensure token-aware source rewriting preserves code formatting and comments.

Accept when:

- All rule implementations requiring token stream analysis pass automated syntax tree and rule test suites.
- Automated source code rewrites and import reorganization routines preserve adjacent trivia, comments, and formatting without token displacement.

## Enforcement

- Verified by: Continuous integration test suites and automated rule regression checks.
- Verified by: Architectural review and peer code review for new rule additions and source transformation logic.
- Violation handling: Pull requests introducing independent tokenizers or bypassing the standardized token container will be blocked at review.
- Exception process: Exceptions must be submitted to the compiler architecture team with empirical benchmarks demonstrating that token access is unnecessary for the diagnostic.
