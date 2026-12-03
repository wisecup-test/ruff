---
version: 2
name: 2672595d-8e04-4d4f-a8b7-e5f1f6a3faca-crate-expression-callchainlayout-module-adoption-for-chained-expression-formatting-chained-expression-formatting-implementations-subscript-attribute
description: "crate::expression::CallChainLayout Module Adoption for Chained Expression Formatting: Chained Expression Formatting Implementations Subscript Attribute"
metadata:
  actual:
    adr_id: 2672595d-8e04-4d4f-a8b7-e5f1f6a3faca
    status: accepted
    candidate_group_id: 7e27aa91-eb7c-420f-8b63-444a2201a686
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
---

# crate::expression::CallChainLayout Module Adoption for Chained Expression Formatting: Chained Expression Formatting Implementations Subscript Attribute

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/expression/**`

## Context

- Chained syntax constructs such as attribute accesses, indexing operations, and function invocations frequently appear in sequence as fluent expressions.
- Independent formatting of adjacent expression nodes leads to conflicting line-wrapping boundaries and irregular indentation structures across expression chains.
- The formatting architecture introduces crate::expression::CallChainLayout alongside ruff_python_ast::AnyNodeRef to centralize layout calculation across chainable expression formatting rules.

## Problem Statement

Formatting chained expressions in syntax trees requires consistent line wrapping, parenthesization, and indentation across disparate expression variants. When expression formatters handle call, attribute, and subscript nodes in isolation without a centralized layout protocol, formatting outcomes exhibit inconsistent break decisions across chained invocations.

## Decision

- **R-2672595D-001** MUST: Chained expression formatting implementations for subscript, attribute, and call expression nodes MUST coordinate multi-node line breaks and indentation through crate::expression::CallChainLayout.

## Policy Block

In scope:

- Formatting rules for expression nodes capable of participating in fluent chains
- Syntax tree formatting modules handling call, attribute access, and subscript expressions

Out of scope:

- Formatting rules for statement-level syntax nodes
- Terminal literal expressions that do not participate in multi-node chained operations

## Rationale

- Delegating expression chain layout to crate::expression::CallChainLayout ensures that multi-line splits and fluent call layout choices remain uniform across calls, attributes, and subscripts.
- Utilizing ruff_python_ast::AnyNodeRef provides an untyped borrowed reference mechanism that decouples layout planning from concrete AST node ownership.
- Implementing standardized formatting contracts such as FormatRuleWithOptions enables consistent option propagation across nested expression formatters.

## Consequences

Positive:

- Eliminates divergent line-break and parenthesization logic across chained expression nodes.
- Centralizes fluent call-chain formatting optimizations within a single layout coordinator module.
- Standardizes AST node inspection across formatting implementations via unified node references.

Negative:

- Couples expression formatting implementations for calls, attributes, and subscripts to the internal interface of the chain layout coordinator.
- Increases formatting abstraction complexity for simple expression trees that do not form extended chains.

## Alternatives

- Autonomous per-node layout calculation within individual expression formatters (rejected)
  Rejected because: Leads to fragmented layout logic and contradictory indentation decisions across chained expression nodes
  When valid: Valid only in simple syntax trees where multi-node expression chaining does not occur
- Post-processing string rewrite pass for chained expressions (rejected)
  Rejected because: Discards semantic AST context and introduces performance overhead during formatting passes
  When valid: Valid when AST node references and layout metadata are unavailable during initial formatting passes

## Risks

- Changes to layout heuristics in the chain layout module can alter formatting across all chained expression types simultaneously
  Mitigation: Maintain comprehensive snapshot and regression test suites covering multi-element expression chain variations
  Owner: engineering team
- Mismatched AST node references during traversal could cause erroneous layout classification
  Mitigation: Validate node reference integrity through strict type constraints on node reference conversions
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
- Expression formatters implementing chain layout delegation must pass borrowed AST node references into the shared layout coordinator to determine chain entry points and line-breaking boundaries.
- Formatting options and preview flags governing fluent chain formatting must be routed through the layout coordinator rather than queried independently in child formatters.

## Continuation Context

Verify commands:

- Discover the workspace test execution script from the repository manifest and execute formatting suite tests covering expression nodes.
- Discover the static analysis and linting script from the project configuration and execute compliance checks across expression formatting modules.

Accept when:

- All expression formatting verification test suites execute successfully with zero regression failures across call, attribute, and subscript expressions.
- Verification checks confirm that all chained expression formatting implementations delegate chain boundary and line-breaking calculations to the centralized layout module.

## Enforcement

- Verified by: Continuous integration test pipelines validating expression formatting test suites
- Verified by: Peer code review verifying expression formatters conform to the shared chain layout contract
- Violation handling: Pull requests containing expression formatters that implement independent chain layout logic are blocked from merging
- Violation handling: Violations identified during code review require refactoring to delegate layout decisions to the shared layout module
- Exception process: Exceptions require documented architectural review detailing why an expression variant cannot participate in shared chain layout coordination.
- Exception process: Approved exceptions must be tracked with rationale in the repository issue tracking system.
