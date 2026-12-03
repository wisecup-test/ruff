---
version: 2
name: 8d0fe08a-6530-413d-a4c2-38562159f5d1-lintcontext-internal-module-adoption-before-implementing-updating-rule-logic-that
description: "LintContext Internal Module Adoption: Before Implementing Updating Rule Logic That"
metadata:
  actual:
    adr_id: 8d0fe08a-6530-413d-a4c2-38562159f5d1
    status: accepted
    candidate_group_id: 9a31d908-8330-4447-8417-ccf40f3ff168
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/**
      - src/rules/**
---

# LintContext Internal Module Adoption: Before Implementing Updating Rule Logic That

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/checkers/**`
- `src/rules/**`

## Context

- Diagnostic rules across the static analysis engine require uniform access to source code metadata, configuration parameters, and semantic tokens.
- Independent rule implementations require a standardized interface to avoid redundant parsing and divergent parameter lists across checker boundaries.
- Evidence across 37 rule modules demonstrates consistent dependency on the internal LintContext abstraction to provide unified inspection capabilities.

## Problem Statement

Diagnostic rules require rich contextual state—including token streams, source locators, comment ranges, and configuration flags—to detect violations and generate fixes. Exposing disparate lower-level dependencies directly to every rule introduces inconsistent inspection patterns, tight coupling to traversal mechanisms, and function signature bloat across hundreds of rule implementations.

## Decision

- **R-8D0FE08A-001** MUST: Before implementing or updating rule logic that relies on workspace or ecosystem dependencies, developers MUST discover the authoritative repository lock file and verify resolved dependency versions against declared ranges.

## Policy Block

In scope:

- Rule evaluation modules responsible for static analysis, syntax checking, and diagnostic emission.
- Handlers processing syntax tree nodes, logical lines, tokens, comments, and file header directives.

Out of scope:

- Standalone data serialization routines and external command-line interface argument parsers.
- Low-level parser generation algorithms and primitive token definitions.

## Rationale

- Standardizing on LintContext provides an encapsulated, coherent interface for rules to query AST structure, text ranges, and lint configuration without directly coupling to traversal mechanics.
- Consistent context passing across 37 rule modules ensures uniform emission of violation diagnostics and centralized management of fix edits.
- Decoupling rule logic from underlying parser data structures simplifies upstream refactoring of syntax tree representations while preserving rule stability.

## Consequences

Positive:

- Provides a consistent, ergonomic API surface for rule authors across all diagnostic checks.
- Isolates syntax tree traversal mechanics and source locator state from rule-specific inspection logic.
- Enables centralized caching and lazy computation of token ranges, comment positions, and locator indices.

Negative:

- Couples diagnostic rule signatures to changes in the LintContext interface contract.
- Passes broad context objects to simple rules that only require minimal token or file inspection metadata.

## Alternatives

- Pass individual parser and configuration parameters directly into each rule evaluation function (rejected)
  Rejected because: Causes function signature explosion and widespread churn across rules whenever an ambient inspection capability is added or modified
  When valid: In small-scale inspection tools with fewer than five fixed diagnostic rules
- Global singleton state access for source locators and configuration state (rejected)
  Rejected because: Prevents concurrent multi-threaded execution and compromises deterministic, thread-safe rule evaluation
  When valid: In single-threaded command-line scripts without parallel execution requirements

## Risks

- Broadening the LintContext API surface can create an overly large interface that is difficult to maintain and mock.
  Mitigation: Segregate specialized context access into focused traits or internal helper components to avoid an unmaintainable god-object interface.
  Owner: Core Architecture Team
- Excessive eager data extraction within LintContext could introduce performance bottlenecks across large file batches.
  Mitigation: Employ lazy evaluation and memoized accessor patterns for computationally expensive source properties.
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
- Pass LintContext by immutable reference to rule evaluation routines to guarantee thread safety and prevent unintended state mutations during traversal.
- Utilize context-provided range utilities and locator methods rather than manually calculating character offsets or line numbers.

## Continuation Context

Verify commands:

- Discover and execute the repository test suite for all diagnostic rule modules to ensure rules evaluate correctly against target fixtures.
- Run the project static analysis and linting verification scripts to validate adherence to context parameter conventions across all rule implementations.

Accept when:

- All diagnostic rule test cases pass without regressions in violation detection or fix generation.
- Rule signatures consistently accept LintContext without introducing redundant ambient parameter passing.

## Enforcement

- Verified by: Continuous integration automated test suites
- Verified by: Automated structural and linter policy checks in pipeline workflows
- Verified by: Peer code review for all new and modified rule implementations
- Violation handling: Pull requests containing rule implementations that bypass LintContext will fail automated review checks and require refactoring before merge approval.
- Exception process: Exceptions for specialized diagnostic routines requiring isolated execution environments require review approval from the architecture leads and documented rationale.
