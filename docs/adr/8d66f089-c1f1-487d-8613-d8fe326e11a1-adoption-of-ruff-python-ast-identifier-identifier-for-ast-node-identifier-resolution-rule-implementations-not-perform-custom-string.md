---
version: 2
name: 8d66f089-c1f1-487d-8613-d8fe326e11a1-adoption-of-ruff-python-ast-identifier-identifier-for-ast-node-identifier-resolution-rule-implementations-not-perform-custom-string
description: "Adoption of ruff_python_ast::identifier::Identifier for AST Node Identifier Resolution: Rule Implementations Not Perform Custom String"
metadata:
  actual:
    adr_id: 8d66f089-c1f1-487d-8613-d8fe326e11a1
    status: accepted
    candidate_group_id: 8ebca6b6-f39f-410b-b786-8227e347f91e
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/ast/**
      - src/rules/**
---

# Adoption of ruff_python_ast::identifier::Identifier for AST Node Identifier Resolution: Rule Implementations Not Perform Custom String

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/checkers/ast/**`
- `src/rules/**`

## Context

- The codebase implements syntax validation and lint rules across multiple distinct rule suites.
- Rule implementations require precise source spans to anchor diagnostics on identifier tokens rather than broad statement spans.
- Syntax representation and node identification abstractions are centralized within the ruff_python_ast library across thirty-nine rule implementations.
- Standardizing on a shared AST and identifier resolution module ensures uniform diagnostic precision across all checkers.

## Problem Statement

Lint rules need to compute accurate diagnostic source ranges for syntax nodes across diverse rule sets without duplicating AST traversal logic or relying on brittle manual text parsing.

## Decision

- **R-8D66F089-001** MUST_NOT: Rule implementations MUST NOT perform custom string slicing or manual byte offset calculations to identify syntax node names when ruff_python_ast::identifier::Identifier provides the source location.

## Policy Block

In scope:

- All rule implementations inspecting syntax tree constructs and emitting diagnostics.
- AST visitor implementations and checkers operating over parsed syntax models.

Out of scope:

- Non-AST inspections such as line-based text or configuration linters.
- Lexer token stream analysis executing prior to AST generation.

## Rationale

- Centralizing identifier extraction through ruff_python_ast::identifier::Identifier guarantees uniform token location resolution across all rule implementations.
- Leveraging shared AST node abstractions and visitor structures eliminates duplicate syntax parsing implementations across thirty-nine distinct rule modules.
- Preserves separation between syntax tree modeling and rule-specific diagnostic evaluation.

## Consequences

Positive:

- Standardizes diagnostic source range calculation across all rule implementations.
- Eliminates redundant syntax tree traversal and token parsing across rule suites.
- Decouples rule diagnostic emission from concrete lexer token offsets through structured identifier traits.

Negative:

- Creates architectural coupling across rule modules to ruff_python_ast schema and trait definitions.
- Requires rule authors to understand internal visitor lifecycles and identifier resolution contracts rather than raw text slices.

## Alternatives

- Manual string scanning and byte offset arithmetic within individual rule implementations (rejected)
  Rejected because: Prone to desynchronization errors, duplicates parsing logic across rule suites, and complicates multi-line span calculation.
  When valid: Viable only in isolated single-file scripts lacking structured AST infrastructure.
- Direct coupling to third-party parser AST nodes within individual rule modules (rejected)
  Rejected because: Exposes rule implementations directly to external AST breaking changes and precludes project-specific identifier resolution extensions.
  When valid: Viable when a project does not maintain an internal syntax representation layer.

## Risks

- AST schema evolutions in ruff_python_ast could require widespread signature updates across rule implementations.
  Mitigation: Encapsulate breaking AST node modifications behind stable identifier traits and helper functions.
  Owner: Architecture Team
- Improper visitor implementations in rule checks could introduce redundant syntax traversals.
  Mitigation: Standardize on single-pass visitor patterns and shared AST helper predicates across rule suites.
  Owner: Rule Development Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When declaring diagnostic violations on named syntax constructs, invoke ruff_python_ast::identifier::Identifier to obtain the exact token range.
- Reuse existing visitor implementations from ruff_python_ast::visitor rather than defining bespoke traversal loops when inspecting nested statement bodies.

## Continuation Context

Verify commands:

- Discover the workspace build and test invocation directives from the repository configuration and execute the unit and integration test suite.
- Discover the linting and static analysis commands declared in the project workspace manifest and run them to verify rule compliance.

Accept when:

- All workspace unit and integration test suites pass without regressions.
- Static analysis and architectural conformance checks complete with zero errors.

## Enforcement

- Verified by: Automated continuous integration test suites and static analysis passes.
- Verified by: Mandatory peer code reviews for all rule additions and modifications.
- Violation handling: Automated check failure blocking pull request merge on non-conforming AST access patterns.
- Violation handling: Rejection in code review for rule implementations using manual token offset calculations.
- Exception process: Submit an architectural review request with technical rationale when a syntax construct cannot be resolved through ruff_python_ast::identifier::Identifier.
