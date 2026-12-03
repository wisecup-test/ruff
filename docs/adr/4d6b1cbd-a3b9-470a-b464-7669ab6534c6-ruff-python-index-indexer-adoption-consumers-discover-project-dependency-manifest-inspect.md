---
version: 2
name: 4d6b1cbd-a3b9-470a-b464-7669ab6534c6-ruff-python-index-indexer-adoption-consumers-discover-project-dependency-manifest-inspect
description: "ruff_python_index Indexer Adoption: Consumers Discover Project Dependency Manifest Inspect"
metadata:
  actual:
    adr_id: 4d6b1cbd-a3b9-470a-b464-7669ab6534c6
    status: accepted
    candidate_group_id: f6ae4495-eb0d-4af9-b8d0-969fc57b37b7
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# ruff_python_index Indexer Adoption: Consumers Discover Project Dependency Manifest Inspect

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- Multiple lint rules, line checkers, and directive parsers require access to token positions, comment boundaries, and trivia offsets.
- Repeated manual scanning of token streams across dozens of distinct rules creates redundant computational overhead and maintenance divergence.
- A dedicated workspace module provides indexed token lookup and trivia extraction to coordinate lexical inspections across the linter engine.

## Problem Statement

Lint rules and source checkers need to inspect token positions, comment ranges, and trivia offsets without incurring the performance penalty of re-scanning raw token sequences for every active rule.

## Decision

- **R-4D6B1CBD-001** MUST: Consumers MUST discover the project dependency manifest and inspect the repository lock or resolution artifact to determine exact dependency resolution before implementing indexing logic.

## Policy Block

In scope:

- Linter checkers analyzing physical lines, logical lines, and import statements
- Lint rule implementations inspecting comment ranges, trivia boundaries, or token positions
- Directive extraction logic locating suppression comments and sorting directives

Out of scope:

- Pure AST transformations and visitors that do not inspect tokens or source ranges
- Non-linter utility modules devoid of source parsing responsibilities

Exceptions:

- **EXC-001** A rule operates strictly on AST nodes without requiring token coordinates or comment ranges
  Approval: Core linter maintainers
  Documentation: Document why token indexing is unneeded in the rule module header

## Rationale

- Centralizing token and comment indexing in ruff_python_index avoids duplicate traversal logic and unifies trivia handling across disparate lint rules.
- Constructing an Indexer once per parsed unit allows multiple checkers to perform fast offset and range queries with shared state.
- Evidence across seventeen files demonstrates consistent reliance on Indexer as the canonical abstraction for token coordinate lookups.

## Consequences

Positive:

- Eliminates repeated token scans across independent lint rules by computing index lookups once per parsed module.
- Provides unified and consistent comment range, trivia boundary, and lexical offset resolution across the entire linter.
- Decouples AST syntax traversal from physical token and whitespace coordinates.

Negative:

- Rule authoring requires familiarity with the Indexer API contract rather than directly consuming raw token streams.
- Changes to Indexer data structures propagate across numerous rule implementations and checkers.

## Alternatives

- Direct token stream traversal inside individual rule implementations (rejected)
  Rejected because: Forces duplicate token iteration logic across every rule, degrades linting throughput, and leads to inconsistent comment and trivia range calculations.
  When valid: Single-purpose standalone utilities where importing an indexer abstraction introduces unnecessary module overhead.
- Embedding trivia and comment indices directly into AST node metadata (rejected)
  Rejected because: Increases AST memory footprint and bloats parser output for syntax passes that do not require comment or whitespace metadata.
  When valid: Small compilers or interpreters with minimal AST node variations and no independent trivia analysis passes.

## Risks

- Performance regression or memory bloat if Indexer structures cache excessive token metadata.
  Mitigation: Maintain thorough unit and integration test coverage for Indexer token indexing methods.
  Owner: Core Engineering Team
- Coupling rule implementations too tightly to Indexer internal representation.
  Mitigation: Expose narrow, immutable accessor methods and avoid leaking mutable indexing internals to rule authors.
  Owner: Core Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Initialize Indexer once per module parsing pass and thread immutable references through checker routines and lint contexts.
- Consult the workspace module documentation to verify available indexing methods before implementing new trivia-sensitive rules.

## Continuation Context

Verify commands:

- Discover the project build and test runner from the repository manifest and execute all unit and integration test suites.
- Discover the linter and compiler verification commands from the project configuration and execute them across the workspace.

Accept when:

- All lint rule checks and directive extractors compile and pass automated test suites using Indexer queries.
- No lint rules or checker routines perform redundant raw token scans when an Indexer reference is available.
- Verification scripts discovered from the project manifest execute without errors or warnings.

## Enforcement

- Verified by: Automated test suites discovered from the repository manifest.
- Verified by: Peer code review during pull request inspection.
- Violation handling: Pull requests introducing redundant token iteration in rules where an Indexer is available will be blocked.
- Violation handling: Violations detected during code review must be refactored to consume the standard Indexer API.
- Exception process: Exceptions require architectural review and justification demonstrating why an isolated rule cannot consume the Indexer abstraction.
- Exception process: Approved exceptions must be tracked in issue tracking systems and scoped to specific modules.
