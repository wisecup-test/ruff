---
version: 2
name: 6f71ac34-0171-4200-8e95-b15812b2a482-bitflags-adoption-for-parser-state-management-parsing-subsystem-define-combinable-configuration-options
description: "bitflags Adoption for Parser State Management: Parsing Subsystem Define Combinable Configuration Options"
metadata:
  actual:
    adr_id: 6f71ac34-0171-4200-8e95-b15812b2a482
    status: accepted
    candidate_group_id: 0842944f-75b9-438a-935b-b6704a29d2dd
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/parser/**
---

# bitflags Adoption for Parser State Management: Parsing Subsystem Define Combinable Configuration Options

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_parser`

Applies to:
- `src/parser/**`

## Context

- Syntax analysis and token parsing require tracking multiple orthogonal boolean states and parsing options across expressions and statements.
- Representing multiple flags via collections of distinct boolean fields increases memory overhead and clutters function signatures.
- Using raw integer masks lacks compile-time type safety, risking improper bitwise operations and mismatched flag sets across parser modules.
- The codebase establishes bitflags macro usage across parser modules to provide compact, type-safe bitmask structures.

## Problem Statement

Parser implementations require tracking numerous contextual states and options across grammar expressions. Managing these states using individual boolean flags leads to high memory overhead and unwieldy function signatures, while raw integer bitmasks compromise type safety and lead to error-prone bitwise operations. The architecture requires a uniform, type-safe mechanism to represent and manipulate combinable flag sets with zero runtime overhead.

## Decision

- **R-6F71AC34-001** MUST: The parsing subsystem MUST define combinable configuration options and contextual parsing states using the bitflags::bitflags macro.

## Policy Block

In scope:

- Contextual state flags and parsing options within syntax parsing modules
- Combinable bitmask definitions across token processing and expression analysis

Out of scope:

- Mutually exclusive state representations where an enumeration is required
- Public AST node representations that require separate semantic structures

## Rationale

- The bitflags library provides zero-cost abstractions that compile directly to primitive integer operations while guaranteeing type safety.
- Adopting the bitflags::bitflags macro standardizes flag definitions across expression parsing and parser initialization, preventing disparate state patterns.
- Compact bitmask representations reduce the memory footprint of parser state during deep recursion and syntax tree traversals.

## Consequences

Positive:

- Ensures compile-time type safety preventing accidental mixing of incompatible flag sets.
- Reduces memory overhead by packing multiple boolean options into compact integer-backed bitmasks.
- Standardizes bitwise operations through idiomatic methods and operator implementations across all parser modules.

Negative:

- Introduces a compile-time dependency on an external macro library.
- Macro expansion adds a layer of indirection when navigating generated method definitions in source code.

## Alternatives

- Raw integer primitives with manual constant bitmask definitions (rejected)
  Rejected because: Lacks compile-time type safety and permits accidental bitwise manipulation with incompatible types
  When valid: When writing low-level platform interfaces with strict foreign binary compatibility constraints
- Structures with individual boolean fields for each parser state flag (rejected)
  Rejected because: Incurs significant memory overhead per state instance and results in verbose initialization and function parameter lists
  When valid: When flags are strictly independent and memory layout efficiency is not a consideration

## Risks

- Incompatible updates or breaking macro syntax changes across library versions.
  Mitigation: Pin and verify the exact resolved version in the project lock artifact prior to applying updates.
  Owner: engineering team
- Overuse of bitflags for mutually exclusive states where an enum would better represent domain semantics.
  Mitigation: Enforce code review checks to ensure bitflags are used exclusively for combinable orthogonal states.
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
- Define all bitmask constants inside the bitflags macro block with explicit integer literals representing distinct bit positions.
- Expose helper methods on the generated bitflags struct for querying common combinations of parser state.

## Continuation Context

Verify commands:

- Discover the repository build script from the project manifest and execute the primary test suite.
- Discover and run the project static analysis and linting verification tasks to ensure bitflags macro usage adheres to codebase conventions.

Accept when:

- All unit and integration test suites discovered via project configuration pass with zero errors.
- Type checking and static analysis verification workflows pass with no warnings or type errors regarding flag structures.

## Enforcement

- Verified by: Continuous integration test suite executions validating parser flag operations.
- Verified by: Peer code review checking adherence to bitflags macro usage instead of primitive bitmasks.
- Violation handling: Reject pull requests introducing raw bitmask integers or loose boolean parameter lists for combinable parser states.
- Violation handling: Require refactoring to bitflags::bitflags structures before code merge.
- Exception process: Submit an architectural review request detailing why bitflags cannot accommodate the specific memory layout or external interface requirement.
- Exception process: Document any approved exception directly alongside the exceptional type definition.
