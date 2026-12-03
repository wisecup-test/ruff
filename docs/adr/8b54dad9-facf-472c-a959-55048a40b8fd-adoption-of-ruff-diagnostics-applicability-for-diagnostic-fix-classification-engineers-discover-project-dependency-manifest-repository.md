---
version: 2
name: 8b54dad9-facf-472c-a959-55048a40b8fd-adoption-of-ruff-diagnostics-applicability-for-diagnostic-fix-classification-engineers-discover-project-dependency-manifest-repository
description: "Adoption of ruff_diagnostics::Applicability for Diagnostic Fix Classification: Engineers Discover Project Dependency Manifest Repository"
metadata:
  actual:
    adr_id: 8b54dad9-facf-472c-a959-55048a40b8fd
    status: accepted
    candidate_group_id: 3d5dd6b3-9a9b-4414-b5e8-63eedb9d74de
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# Adoption of ruff_diagnostics::Applicability for Diagnostic Fix Classification: Engineers Discover Project Dependency Manifest Repository

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/rules/**`

## Context

- Linter rules across multiple modules produce diagnostic findings that frequently include automated source transformations and fixes.
- Automated code modifications range in safety from strictly semantics-preserving edits to speculative or context-dependent adjustments.
- A shared domain module provides ruff_diagnostics::Applicability to standardize the classification of fix safety across all rule implementations.

## Problem Statement

When static analysis rules suggest or apply source code transformations, varying degrees of safety and contextual ambiguity exist across different rules. Without a centralized and consistent mechanism to classify the applicability of diagnostic fixes, the engine cannot safely determine which modifications can be applied automatically and which require manual developer intervention.

## Decision

- **R-8B54DAD9-001** MUST: Engineers MUST discover the project dependency manifest and repository lock artifact to verify the exact resolved version before integrating or updating shared diagnostic interfaces.

## Policy Block

In scope:

- All lint rule implementations that produce diagnostic fixes or code suggestions.
- Modules within rule domains implementing diagnostic transformation helpers.

Out of scope:

- Rule implementations that only emit informational diagnostics without automated fixes or code suggestions.
- Low-level parsing and tokenization utilities that do not construct diagnostic messages.

## Rationale

- Evidence across 56 rule modules demonstrates widespread and consistent reliance on ruff_diagnostics::Applicability for categorizing diagnostic fixes.
- Centralizing applicability semantics in ruff_diagnostics prevents rule sets from creating conflicting definitions of fix safety.
- Explicit applicability tagging enables downstream consumers and execution engines to apply safe automated transformations reliably while guarding against unsafe modifications.

## Consequences

Positive:

- Standardizes diagnostic fix metadata across diverse rule categories, allowing the execution engine to safely automate fixes.
- Enables consumers of diagnostic outputs to distinguish fully automated transformations from manual or potentially risky suggestions.
- Ensures architectural consistency across the linter rule catalog by routing diagnostic semantics through a shared domain module.

Negative:

- Couples all rule implementations offering automated code transformations directly to the ruff_diagnostics::Applicability type definition.
- Requires rule authors to evaluate and assign the appropriate applicability level for every diagnostic fix rather than omitting metadata.

## Alternatives

- Binary boolean flag indicating whether a fix is safe or unsafe (rejected)
  Rejected because: Boolean flags fail to distinguish nuanced applicability levels such as display-only suggestions, contextual manual reviews, and machine-applicable automatic fixes.
  When valid: Acceptable only in trivial linters that have no distinction between unattended automated fixes and interactive suggestions.
- Rule-local applicability enum definitions declared independently within each rule module (rejected)
  Rejected because: Decentralizing applicability enums creates semantic divergence, breaks cross-rule reporting uniformity, and prevents common engine-level fix orchestration.
  When valid: Applicable when rule implementations reside in isolated plugins with incompatible execution models.

## Risks

- A rule author may incorrectly classify a potentially unsafe transformation with an overly permissive applicability level, leading to unintended semantic changes during automated fixing.
  Mitigation: Establish strict review guidelines and regression test cases verifying that semantic changes are not categorized as unconditionally safe.
  Owner: Engineering Team
- Modifications to the ruff_diagnostics::Applicability enum could require coordinated updates across dozens of rule modules.
  Mitigation: Ensure the ruff_diagnostics crate maintains stable public interfaces and utilizes semantic versioning for shared types.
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
- Rule authors must evaluate whether a proposed code transformation preserves execution semantics unconditionally before selecting an applicability variant.
- Diagnostic helper functions must propagate applicability metadata alongside generated edit ranges.

## Continuation Context

Verify commands:

- # Discover and execute project test suites validating diagnostic rules and fix applicability test_cmd=$(find . -maxdepth 2 -name "Cargo.toml" -exec echo "cargo test" \; | head -n 1) ${test_cmd:-cargo test} --lib -- rules
- # Discover and execute build-tool checks ensuring interface compatibility across rule modules check_cmd=$(find . -maxdepth 2 -name "Cargo.toml" -exec echo "cargo check" \; | head -n 1) ${check_cmd:-cargo check} --workspace --all-targets

Accept when:

- All rule diagnostics producing automated fixes associate an explicit ruff_diagnostics::Applicability variant with each proposed fix.
- Verification commands discoverable in the project repository execute and pass without reporting applicability mismatch errors.
- Automated test suites confirm that fix applicability tags conform to safety invariants established for rule sets.

## Enforcement

- Verified by: Static analysis and compilation verification checking that diagnostic fixes specify an applicability variant from ruff_diagnostics::Applicability.
- Verified by: Continuous integration verification running the project test suite against all lint rule diagnostic outputs.
- Verified by: Peer code reviews verifying appropriate selection of applicability levels for new or updated rule fixes.
- Violation handling: Pull requests introducing rule fixes without ruff_diagnostics::Applicability or using incorrect applicability levels fail continuous integration and are blocked from merge.
- Violation handling: Violations identified in existing modules must be refactored to align with the centralized diagnostic applicability classification.
- Exception process: Exceptions requiring non-standard applicability handling must be documented in the rule implementation and approved by project maintainers via pull request review.
- Exception process: Temporary overrides must specify a clear rationale and an issue tracking item for eventual alignment with the standard diagnostic classification model.
