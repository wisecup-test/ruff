---
version: 2
name: 52ef7eaf-c6b9-4b10-9865-abc336292d77-adoption-of-crate-parser-parser-module-for-syntax-parsing-when-external-dependencies-token-abstractions-such
description: "Adoption of crate::parser::Parser Module for Syntax Parsing: When External Dependencies Token Abstractions Such"
metadata:
  actual:
    adr_id: 52ef7eaf-c6b9-4b10-9865-abc336292d77
    status: accepted
    candidate_group_id: 0159119f-865c-4ba0-9bff-71b2a68bb4b2
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# Adoption of crate::parser::Parser Module for Syntax Parsing: When External Dependencies Token Abstractions Such

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_parser`

Applies to:
- `src/**`

## Context

- Syntax parsing requires managing parser configuration, token streams, range tracking, and parser progression without leaking mutable parser state across public package boundaries.
- The parser crate organizes parsing logic around an internal crate::parser::Parser structure that consumes crate::parser::ParseOptions and token streams such as ruff_python_ast::token::Tokens.
- Public consumers interact through dedicated entrypoint contracts such as parse_module, parse_expression, parse_expression_range, and parse_parenthesized_expression_range, ensuring caller isolation from parser internals.
- Internal progress tracking structures observe parser positioning to detect parsing stalls and handle diagnostic state transitions.

## Problem Statement

Unstructured syntax parsing architectures often expose mutable parsing state, ad-hoc option configurations, and parser token iterators directly to callers, leading to brittle parser boundaries and inconsistent progress tracking during syntax tree generation. A standardized internal module architecture is required to encapsulate stateful parsing logic and configuration while providing clean, deterministic functional interfaces for module and expression parsing.

## Decision

- **R-52EF7EAF-001** MUST: When external dependencies or token abstractions such as ruff_python_ast::token::Tokens are versioned, consumers MUST discover the project manifest and resolve the exact locked version from the lock artifact prior to modifying parser token contracts.

## Policy Block

In scope:

- Implementation of syntax parsing routines, parser progress monitors, and public syntax tree generation entrypoints within the parser package.

Out of scope:

- Downstream code analysis, linting passes, and AST traversal utilities operating exclusively on generated immutable AST nodes.

## Rationale

- Encapsulating parsing mechanics inside crate::parser::Parser establishes a clear boundary between stateful token consumption and stateless caller facades.
- Standardizing parser configuration through crate::parser::ParseOptions guarantees consistent parsing semantics across module-level and expression-level entrypoints.
- Dedicated progress monitoring tied to crate::parser::Parser execution prevents infinite parsing loops and isolates diagnostic tracking from AST production.

## Consequences

Positive:

- Centralized parser state and configuration management within the internal parser module.
- Consistent public entrypoint semantics across varied parsing scopes such as full modules and sub-expressions.
- Isolated progress tracking that facilitates robust error handling and loop detection.

Negative:

- Internal parser modifications require coordinating changes between internal Parser structures, configuration options, and public facade wrappers.
- Functional facades must instantiate parser contexts per invocation, requiring careful allocation control for high-throughput workloads.

## Alternatives

- Expose stateful Parser instances directly to external consumers (rejected)
  Rejected because: Exposing stateful parser lifecycles creates tight coupling between callers and internal token cursor management, increasing the risk of inconsistent parser state and memory leakage.
  When valid: When building interactive incremental compiler daemons that require external control over suspended parser coroutines.
- Standalone independent parsing functions without a unified internal Parser module (rejected)
  Rejected because: Independent parsing functions duplicate configuration parsing, token stream management, and progress monitoring logic, creating divergence across entrypoint behaviors.
  When valid: When parsing trivial micro-grammars with no shared options or progress monitoring requirements.

## Risks

- Tight coupling between internal parser progress tracking and core Parser state could impede modular refactoring of tokenizer stages.
  Mitigation: Maintain clean interface boundaries between token consumption primitives and Parser advancement callbacks.
  Owner: engineering team
- Public facade functions may diverge if new entrypoints bypass standard ParseOptions configuration paths.
  Mitigation: Enforce uniform parser instantiation pathways through comprehensive integration and contract verification tests.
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
- Construct all public entrypoints as thin wrappers delegating to crate::parser::Parser with configured crate::parser::ParseOptions.
- Verify that parser progression monitors detect non-advancing token streams to trigger appropriate syntax error recovery.

## Continuation Context

Verify commands:

- Discover the workspace build and test orchestration commands from repository configuration and execute the parser test suite.
- Run repository static analysis and interface contract checks to verify public API exports remain restricted to designated facade functions.

Accept when:

- All parser unit and integration tests covering module and expression parsing pass without error.
- Public parser contracts expose only approved stateless functional entrypoints while internal parser structures remain encapsulated.

## Enforcement

- Verified by: Automated continuous integration test suites and static analysis checks.
- Verified by: Peer code reviews validating parser encapsulation and public API surface constraints.
- Violation handling: Pull requests exposing mutable parser internals or introducing uncoordinated parser entrypoints are blocked until refactored.
- Exception process: Architectural review and documentation approval required before exposing any lower-level parser execution controls.
