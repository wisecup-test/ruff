---
version: 2
name: 100a20f6-d188-4820-b9aa-d5a3de5ccbd2-ruff-python-trivia-library-adoption-for-python-whitespace-classification-developers-discover-project-manifest-inspect-authoritative
description: "ruff_python_trivia Library Adoption for Python Whitespace Classification: Developers Discover Project Manifest Inspect Authoritative"
metadata:
  actual:
    adr_id: 100a20f6-d188-4820-b9aa-d5a3de5ccbd2
    status: accepted
    candidate_group_id: 4592f3da-caa1-49d4-ad1d-ac640ac2cc18
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# ruff_python_trivia Library Adoption for Python Whitespace Classification: Developers Discover Project Manifest Inspect Authoritative

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/rules/**`

## Context

- Lint rule implementations across multiple rule domains require precise detection of Python whitespace characters when evaluating AST trivia, leading shebangs, decorator placement, and logical line structure.
- Standard library or ad-hoc character classification functions may diverge from Python-specific lexical definitions of whitespace, risking incorrect parsing of indentation, trivia, and token bounds.
- Multiple diagnostic rules independently require whitespace evaluation logic, creating risks of behavioral discrepancies across rule implementations without a shared core module.
- The internal workspace library ruff_python_trivia provides centralized, specification-compliant trivia inspection routines including is_python_whitespace.

## Problem Statement

Decentralized or ad-hoc whitespace identification across lint rules creates inconsistency with the Python lexical specification and risks incorrect violation reporting when navigating comments, string concatenations, decorators, and line boundaries. A unified, dedicated library module is required to ensure consistent whitespace and trivia classification across all linting components.

## Decision

- **R-100A20F6-001** MUST: Developers MUST discover the project manifest and inspect the authoritative lock artifact to verify the exact resolved version and workspace linkage of ruff_python_trivia before introducing new calls.

## Policy Block

In scope:

- All lint rules, diagnostic checkers, and AST visitor routines that inspect or validate whitespace, trivia, comments, or token spacing.
- Workspace modules performing source text tokenization, logical line generation, or source range locator operations.

Out of scope:

- General text formatting utilities that operate on non-Python file types.
- External string serialization routines independent of Python language parsing.

## Rationale

- Centralizing whitespace classification in ruff_python_trivia ensures strict fidelity to Python lexical rules across diverse lint checks.
- The pattern is substantiated across five independent rule implementations spanning multiple distinct linting namespaces.
- Reusing a single optimized routine prevents code duplication and avoids subtly incompatible character handling.

## Consequences

Positive:

- Guarantees identical whitespace semantics across decorator checks, shebang checks, string concatenation rules, and logical line parsers.
- Reduces code duplication across independent lint rule modules.
- Simplifies performance profiling and optimization of core lexical trivia routines.

Negative:

- Introduces an internal crate dependency on ruff_python_trivia across lint rule modules.
- Requires rule authors to learn module-specific trivia abstractions rather than using standard library character checks.

## Alternatives

- Standard library character predicates (rejected)
  Rejected because: Standard character predicates do not match Python lexical specifications for whitespace and trivia handling.
  When valid: Only for non-Python-specific text processing tasks.
- Per-rule inline whitespace checking (rejected)
  Rejected because: Duplicating character match logic causes behavioral drift and increases maintenance complexity across rule suites.
  When valid: Never within the Python linting codebase.

## Risks

- Changes to ruff_python_trivia function signatures could break multiple dependent rule modules simultaneously.
  Mitigation: Maintain strict workspace interface contracts and run automated integration test suites across all rule sets.
  Owner: engineering team
- Accidental use of standard library whitespace checks in new rules bypassing ruff_python_trivia.
  Mitigation: Enforce code review checks and automated static analysis to flag unapproved whitespace utilities.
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
- Ensure ruff_python_trivia is declared as a dependency in the module configuration before importing is_python_whitespace.
- When operating on source ranges, retrieve character slices through the locator interface prior to passing bytes or characters to is_python_whitespace.

## Continuation Context

Verify commands:

- Discover and run the project test suite covering lint rules and logical line parsing to verify trivia classification behavior.
- Discover and execute the project compilation and linting verification scripts to ensure uniform dependency usage and rule compliance.

Accept when:

- All rule unit tests and integration tests pass without lexical trivia detection regressions.
- No ad-hoc whitespace evaluation logic is implemented within rule modules.

## Enforcement

- Verified by: Automated continuous integration test execution across the workspace.
- Verified by: Peer code review during rule contribution and modification.
- Violation handling: Pull requests introducing ad-hoc whitespace detection or bypassing ruff_python_trivia will be blocked until refactored.
- Exception process: Architectural exceptions require approval from core maintainers documented in a dedicated issue outlining why Python lexical trivia standards do not apply.
