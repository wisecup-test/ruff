---
version: 2
name: d5997df2-78fd-4619-9f43-77a22f5ff22f-previewmode-module-for-experimental-rule-feature-gating-before-integrating-versioned-dependencies-supporting-preview
description: "PreviewMode Module for Experimental Rule Feature Gating: Before Integrating Versioned Dependencies Supporting Preview"
metadata:
  actual:
    adr_id: d5997df2-78fd-4619-9f43-77a22f5ff22f
    status: accepted
    candidate_group_id: fa12321c-08e7-4751-8279-b814325eb8c5
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# PreviewMode Module for Experimental Rule Feature Gating: Before Integrating Versioned Dependencies Supporting Preview

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/rules/**`

## Context

- Linter rules continually evolve with new diagnostic checks, extended convention sets, and syntax rewrites that can introduce breaking changes or false positives.
- The codebase establishes PreviewMode within the settings types module to control experimental rule execution.
- Rule settings, rule test fixtures, and AST inspection logic coordinate through PreviewMode to distinguish between stable baseline operations and opt-in preview capabilities.

## Problem Statement

Introducing experimental diagnostic rules and configuration expansions without an isolated feature-gating mechanism creates breaking changes and instability for users relying on stable defaults. Without a unified gating abstraction across settings, execution logic, and differential test suites, experimental behaviors leak into stable runs or lack test coverage across both disabled and enabled states.

## Decision

- **R-D5997DF2-001** MUST: Before integrating versioned dependencies supporting preview configuration, engineers MUST inspect the project lock artifact to resolve the exact dependency versions.

## Policy Block

In scope:

- Rule definitions and configuration settings within the linter engine.
- Test suites asserting diagnostics for rules that have experimental or preview behavior.

Out of scope:

- Stable linting rules that exhibit invariant diagnostics regardless of preview flags.
- Core engine execution routines that do not inspect rule-specific preview toggles.

## Rationale

- Centralizing feature gating in PreviewMode ensures that experimental diagnostic behavior is decoupled from stable linting passes.
- Verifying both PreviewMode::Disabled and PreviewMode::Enabled in test suites prevents regressions in baseline behavior while proving that preview enhancements function as intended.
- Encapsulating preview checks within dedicated settings predicates avoids scattering ad-hoc condition checks throughout rule analysis code.

## Consequences

Positive:

- Provides safe staging for experimental diagnostic rules without risking disruption to stable user workflows.
- Enables comprehensive snapshot and differential testing between preview and non-preview configurations.
- Establishes a uniform API contract across rule implementations for querying preview status.

Negative:

- Requires test suites to maintain multiple diagnostic snapshots covering both enabled and disabled states.
- Adds branching logic in rule evaluation and configuration parsing that must eventually be cleaned up upon stabilization.

## Alternatives

- Unconditional rule activation for experimental rules (rejected)
  Rejected because: Exposes consumers to breaking diagnostics and false positives without an explicit opt-in mechanism.
  When valid: Only viable when all introduced rules and expansions are guaranteed stable and non-breaking.
- Separate standalone preview linting engine (rejected)
  Rejected because: Creates code duplication and significant maintenance overhead by duplicating rule analysis pipelines.
  When valid: When experimental features require a fundamentally divergent architecture incompatible with the core engine.

## Risks

- Preview checks might be omitted in new rule branches, leaking experimental diagnostics into stable execution.
  Mitigation: Enforce automated test coverage verifying that rules run cleanly under disabled preview settings.
  Owner: engineering team
- Accumulation of deprecated preview flags after features achieve stability.
  Mitigation: Conduct periodic stabilization audits to graduate or deprecate mature preview flags.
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
- When defining rule settings structs, implement CacheKey and serialization derives alongside preview predicates to maintain cache consistency across preview states.
- In test modules, structure unit tests with parameterized test cases that exercise both PreviewMode::Disabled and PreviewMode::Enabled configurations to capture diagnostic differences.

## Continuation Context

Verify commands:

- Discover and run the project test runner targeting linter rule test suites.
- Execute the project static analysis and linting verification scripts.

Accept when:

- All rule test suites pass with snapshot verifications matching expected diagnostics for both preview states.
- No experimental rule diagnostics trigger under standard configurations where preview mode is disabled.

## Enforcement

- Verified by: Continuous integration test execution validating rule diagnostics across preview configurations.
- Verified by: Peer code review verifying that any newly introduced rule behavior is guarded by PreviewMode.
- Violation handling: Pull requests containing ungated experimental diagnostics or missing dual-mode test cases are blocked from merging.
- Exception process: Exceptions for emergency fixes or non-gated utility rules require approval from the linting architecture leads and documented rationale in the pull request.
