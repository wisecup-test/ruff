---
version: 2
name: bf3b895a-76fd-4a8b-80f8-b5d0f96b6822-lintersettings-centralized-configuration-module-adoption-consumers-discover-repository-dependency-manifest-lock
description: "LinterSettings Centralized Configuration Module Adoption: Consumers Discover Repository Dependency Manifest Lock"
metadata:
  actual:
    adr_id: bf3b895a-76fd-4a8b-80f8-b5d0f96b6822
    status: accepted
    candidate_group_id: 3ae8ba3e-5ec0-47c1-81a6-d64881431ffd
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/ast/**
      - src/rules/**
---

# LinterSettings Centralized Configuration Module Adoption: Consumers Discover Repository Dependency Manifest Lock

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/checkers/ast/**`
- `src/rules/**`

## Context

- Linter rule evaluation and AST inspection require fine-grained configuration including rule enablement, dialect options, and rule-specific parameters.
- Direct access to ambient environment state or ad-hoc parameter passing causes testing friction and non-deterministic diagnostics.
- Multiple rule suites and testing harnesses consistently import and instantiate the centralized settings module to configure rule execution context.

## Problem Statement

Linter rules, checkers, and test harnesses require consistent access to execution settings, rule enablement flags, and rule-specific options without introducing ambient global state, non-deterministic execution, or disparate testing patterns.

## Decision

- **R-BF3B895A-001** MUST: Consumers MUST discover the repository dependency manifest and lock resolution artifact to ground exact resolved versions of all referenced dependencies before implementation.

## Policy Block

In scope:

- All lint rule implementations and AST inspection checkers.
- Automated test harnesses exercising rule behavior, diagnostic generation, and configuration variations.

Out of scope:

- Self-contained utility functions that do not depend on configuration state.
- Language parsing components that operate strictly on source text without configuration parameters.

## Rationale

- Empirical evidence shows eight distinct modules relying on the central settings structure to parameterize both runtime logic and diagnostic tests.
- Centralizing configuration avoids global mutable state and allows rules to be tested across diverse configurations with isolated fixtures.

## Consequences

Positive:

- Eliminates ambient state by threading configuration explicitly through a unified structure.
- Enables deterministic, isolated unit testing of rules with custom options and target environments.
- Standardizes rule configuration lifecycle across execution and diagnostic snapshot testing.

Negative:

- Changes to the central settings structure require broad updates across multiple rule test fixtures.
- Rule-specific configuration schemas increase the overall surface area of the central settings type.

## Alternatives

- Global or thread-local runtime configuration access (rejected)
  Rejected because: Prevents deterministic isolated test execution and complicates multi-threaded analysis.
  When valid: Trivial single-threaded utilities with static immutable configuration.
- Ad-hoc parameter passing of individual rule configuration flags (rejected)
  Rejected because: Creates signature explosion across AST traversal visitors and checkers, harming maintainability.
  When valid: Independent stand-alone helper functions requiring at most a single primitive parameter.

## Risks

- Monolithic settings struct growth may increase compilation times and fixture maintenance overhead.
  Mitigation: Implement default constructors and functional builder patterns to minimize boilerplate when testing single rules.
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
- Consumers MUST initialize rule settings in test fixtures using the designated constructors rather than instantiating raw configurations manually.
- Rule-specific options MUST be grouped into dedicated typed settings structs embedded within the parent settings module.

## Continuation Context

Verify commands:

- Discover the repository build tool and execute the automated test suite targeting rule settings and diagnostics.
- Discover the repository lint and analysis commands to verify compliance with configuration boundaries.

Accept when:

- All automated test suites passing configurations through the settings module execute without diagnostic errors or regressions.
- Repository static validation confirms rule implementations derive configuration exclusively through the designated settings module.

## Enforcement

- Verified by: Automated test suite execution in continuous integration.
- Verified by: Static dependency analysis ensuring rules consume configuration only through the designated settings module.
- Verified by: Peer review of new and modified rule implementations.
- Violation handling: Build rejection upon unauthorized direct access to ambient configuration.
- Violation handling: Test failure when rules bypass the canonical settings initialization patterns.
- Exception process: Exceptions require review and approval from architectural maintainers with documented justification for custom configuration mechanisms.
