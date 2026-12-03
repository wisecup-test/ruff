---
version: 2
name: 7d470fe0-c315-41c5-9834-2872e8c061d5-adoption-of-crate-violation-for-rule-domain-modeling-before-integrating-updating-any-versioned-dependency
description: "Adoption of crate::Violation for Rule Domain Modeling: Before Integrating Updating Any Versioned Dependency"
metadata:
  actual:
    adr_id: 7d470fe0-c315-41c5-9834-2872e8c061d5
    status: accepted
    candidate_group_id: e696ae9d-2b57-433b-b909-5426f86a615c
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of crate::Violation for Rule Domain Modeling: Before Integrating Updating Any Versioned Dependency

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- Linter rules inspect syntax and semantics across diverse domain constructs and must report diagnostic findings in a consistent, structured manner.
- Static analysis of the codebase reveals that across 279 files, lint rule diagnostics adopt a derive-based domain modeling style centered on crate::Violation rather than ad-hoc error reporting.
- Decoupling violation definitions into typed domain structures enables automated metadata generation, localization, documentation extraction, and fix generation.

## Problem Statement

Without a standardized domain model for rule violations, diagnostic reporting across hundreds of linting rules risks inconsistent error messages, missing metadata, fragile string concatenation, and tight coupling between AST inspection logic and user-facing diagnostic formatting.

## Decision

- **R-7D470FE0-001** MUST: Before integrating or updating any versioned dependency involved in domain modeling or syntax inspection, the consumer MUST inspect the repository lock artifact to determine the exact resolved version and verify all called APIs against authoritative version documentation.

## Policy Block

In scope:

- Implementation of linter rules reporting diagnostic violations within AST or token inspection checkers.
- Definition of violation metadata, diagnostic messages, and automated fix descriptors.

Out of scope:

- General compiler infrastructure and non-diagnostic AST transformation passes that do not surface user-facing lint errors.
- Lower-level parser and tokenizer routines that operate prior to semantic rule validation.

## Rationale

- Deriving crate::Violation contracts on dedicated domain structures ensures strong typing and compile-time validation for all rule diagnostics.
- Declarative derive-based modeling isolates violation metadata and formatting logic from syntax traversal algorithms in checker routines.
- Structured violation types allow downstream consumers to serialize diagnostics, generate documentation, and programmatically construct automated fixes.

## Consequences

Positive:

- Enforces uniform diagnostic representation and message formatting across hundreds of distinct lint rules.
- Provides compile-time guarantees that every violation specifies required rule metadata.
- Simplifies test writing by enabling structural assertions against typed violation values rather than brittle string matching.

Negative:

- Requires defining a discrete struct and derive annotation for every new rule or diagnostic variation.
- Slightly increases compilation overhead due to procedural macro expansions across numerous violation types.

## Alternatives

- Dynamic string-based diagnostic reporting directly within checker traversal functions (rejected)
  Rejected because: Omits compile-time validation of rule metadata, creates fragile coupling between traversal logic and text formatting, and inhibits structured downstream serialization.
  When valid: Simple single-file prototype scripts where rule catalogs and metadata registries are unnecessary.
- Centralized monolithic violation enum enumerating all rules in a single module (rejected)
  Rejected because: Creates a central compilation bottleneck requiring global recompilation whenever any individual rule is modified or added.
  When valid: Small domain models with a fixed, closed set of error conditions that rarely change.

## Risks

- Boilerplate accumulation as the number of rules expands into hundreds of discrete types.
  Mitigation: Encapsulate shared derivation logic and formatting patterns within macro derive implementations to minimize per-struct code.
  Owner: engineering team
- Inconsistent field naming or message formatting across domain violation structures.
  Mitigation: Enforce review standards and automated linting over violation definitions to maintain naming and message conventions.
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
- Define domain violation structs in proximity to the rule implementation logic, applying the required derive attributes to satisfy the crate::Violation trait.
- Construct and emit violation instances into the active checker context passing source range information derived from AST nodes.

## Continuation Context

Verify commands:

- Discover the project test runner script from the repository manifest and execute tests covering rule diagnostic violations.
- Discover the static analysis and compilation check command to validate that all violation definitions satisfy trait derive requirements without warnings.

Accept when:

- All diagnostic rule modules define typed structures implementing crate::Violation with successful compilation and derive macro expansion.
- Automated test suites pass, verifying accurate diagnostic message formatting and source range attribution across all rule violations.

## Enforcement

- Verified by: Automated continuous integration compilation and test runs verifying trait conformance.
- Verified by: Peer review on pull requests introducing or modifying rule violation domain structures.
- Violation handling: Pull requests containing raw string diagnostics or missing crate::Violation implementations are blocked by compilation errors and continuous integration gates.
- Violation handling: Violations flagged during code review must be refactored into typed structs prior to merge.
- Exception process: Exceptions require architectural approval from domain modeling leads and documented rationale demonstrating why a typed violation struct is infeasible.
