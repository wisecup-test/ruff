---
version: 2
name: 11d65f6e-7e75-435f-a791-815f8e765b52-adoption-of-ruff-formatter-formatrulewithoptions-for-configurable-syntax-formatting-consumer-inspect-repository-dependency-manifest-lock
description: "Adoption of ruff_formatter::FormatRuleWithOptions for Configurable Syntax Formatting: Consumer Inspect Repository Dependency Manifest Lock"
metadata:
  actual:
    adr_id: 11d65f6e-7e75-435f-a791-815f8e765b52
    status: accepted
    candidate_group_id: 6553d563-1ef0-4275-8687-a5406df0a585
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
      - src/other/**
---

# Adoption of ruff_formatter::FormatRuleWithOptions for Configurable Syntax Formatting: Consumer Inspect Repository Dependency Manifest Lock

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/expression/**`
- `src/other/**`

## Context

- Syntax formatting components require uniform propagation of configuration options across diverse abstract syntax tree nodes.
- Decoupling node-specific layout rules from global formatter options prevents parameter sprawl and inconsistent configuration handling.
- Multiple formatting units implement formatting rules that must adapt based on contextual formatting options.

## Problem Statement

Formatting abstract syntax tree structures requires handling varying contextual options such as quote styles and expansion layouts. Implementing node formatting without a standardized abstraction leads to fragmented parameter passing, inconsistent option threading, and fragile rule composition across syntax handlers.

## Decision

- **R-11D65F6E-001** MUST: The consumer MUST inspect the repository dependency manifest and lock artifact to resolve the exact locked version of ruff_formatter before implementing or modifying format rules.

## Policy Block

In scope:

- Implementation of abstract syntax tree formatting rules that accept configurable formatting options.
- Syntax tree node and expression layout formatting modules.

Out of scope:

- Fixed-token or whitespace-only formatting utilities that operate independently of configuration options.
- Parsing and AST generation passes that precede the formatting phase.

## Rationale

- Implementing ruff_formatter::FormatRuleWithOptions provides a standardized interface for option passing, ensuring consistent formatting behavior across all syntax nodes.
- Static trait enforcement prevents option drift and eliminates duplicate option-plumbing logic across AST formatting handlers.
- Pattern evidence across expression and handler formatting modules confirms that ruff_formatter::FormatRuleWithOptions serves as the primary structural contract for customizable node layout.

## Consequences

Positive:

- Uniform option propagation across syntax tree formatting modules.
- Type-enforced consistency when defining and invoking layout rules.
- Streamlined composability of nested formatting rules within formatting builders.

Negative:

- Requires boilerplate trait implementations and associated option types for each configurable syntax node.
- Tightly couples syntax node formatting implementations to the ruff_formatter rule lifecycle abstractions.

## Alternatives

- Pass explicit configuration structs as function arguments across all formatting functions (rejected)
  Rejected because: Creates parameter proliferation across deeply nested formatting routines and lacks uniform trait composability
  When valid: Simple formatters with minimal nesting and few configuration variants
- Rely on thread-local or global state for formatting options (rejected)
  Rejected because: Violates purity, impedes parallel formatting execution, and obscures configuration dependencies across formatting subtrees
  When valid: Single-threaded monolithic utilities without scoped option overrides

## Risks

- Breaking trait contract changes in upstream ruff_formatter updates
  Mitigation: Enforce strict dependency locking and verify compatibility against the locked version before upgrading
  Owner: engineering team
- Excessive type overhead for simple syntax nodes with static formatting behavior
  Mitigation: Restrict ruff_formatter::FormatRuleWithOptions to nodes requiring dynamic configuration options and use zero-option formatting rules elsewhere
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
- Define format rule structs that implement the options-aware trait alongside public entry point functions for each syntax construct.
- Verify that option-carrying rule types propagate context cleanly into nested builders without bypassing the format context.

## Continuation Context

Verify commands:

- Locate the workspace dependency resolution artifact and verify that the locked version of ruff_formatter matches the active compilation target.
- Run the repository static analysis and test validation suites to confirm all format rule implementations satisfy trait boundaries.

Accept when:

- All configurable formatting rules compile against the resolved ruff_formatter::FormatRuleWithOptions definition without signature warnings.
- Automated unit and regression formatting test suites execute successfully across all syntax test cases.

## Enforcement

- Verified by: Continuous integration compile and test passes.
- Verified by: Automated static verification checks during peer review.
- Violation handling: Build failures when trait implementations fail to satisfy ruff_formatter contracts.
- Violation handling: Rejection during peer code review for rules bypassing the options trait.
- Exception process: Submit an architectural variance request documented in code comments explaining why a node formatter cannot adopt the trait.
- Exception process: Approval required from module maintainers.
