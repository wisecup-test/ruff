---
version: 2
name: c6bd256a-1888-4d4b-b467-7e94a4fdaa07-adoption-of-ruff-python-semantic-modules-for-semantic-module-and-import-tracking-rule-implementations-evaluating-library-specific-semantics
description: "Adoption of ruff_python_semantic::Modules for Semantic Module and Import Tracking: Rule Implementations Evaluating Library Specific Semantics"
metadata:
  actual:
    adr_id: c6bd256a-1888-4d4b-b467-7e94a4fdaa07
    status: accepted
    candidate_group_id: 08aeb78b-4798-4d81-9b0b-adc298a9fc9b
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# Adoption of ruff_python_semantic::Modules for Semantic Module and Import Tracking: Rule Implementations Evaluating Library Specific Semantics

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/rules/**`

## Context

- Static analysis rules frequently inspect code constructs originating from specific standard library or third-party packages.
- Traversing abstract syntax trees for every registered rule introduces significant computational overhead if target dependencies are absent in the analyzed source.
- The codebase centralizes module presence tracking within ruff_python_semantic::Modules to enable efficient early-exit filtering across rule plugins.

## Problem Statement

Rule evaluation across dozens of domain-specific lint modules requires a uniform, high-performance mechanism to detect imported dependencies. In the absence of centralized module presence tracking, individual rules risk executing redundant abstract syntax tree traversals or duplicating ad-hoc import resolution logic, reducing throughput and increasing implementation inconsistency.

## Decision

- **R-C6BD256A-001** MUST: Rule implementations evaluating library-specific semantics MUST query ruff_python_semantic::Modules to confirm module presence before executing syntax node analysis.

## Policy Block

In scope:

- Analysis passes that detect or validate usages of external libraries or standard modules
- Semantic evaluation functions operating over syntax trees requiring import awareness

Out of scope:

- Syntax-only lint checks that evaluate token formatting without module dependencies
- Rules operating purely on raw lexical tokens or comment directives

Exceptions:

- **EXC-20-001** A check inspects universal syntax constructs independent of any imported module namespace
  Approval: Architecture review team sign-off
  Documentation: Document exception in the rule definition module comments

## Rationale

- Querying ruff_python_semantic::Modules eliminates redundant tree traversals by short-circuiting rules when target dependencies are unimported, substantiated across 40 rule implementations.
- Centralized module tracking guarantees consistent symbol and namespace resolution across diverse rule sets.
- Consolidation of import checking into a dedicated semantic model structure reduces memory overhead and improves analysis throughput.

## Consequences

Positive:

- Decreases analysis overhead by short-circuiting syntax inspection when target modules are absent.
- Enforces consistent dependency detection semantics across disparate rule implementations.
- Simplifies individual rule implementations by abstracting import table queries behind ruff_python_semantic::Modules.

Negative:

- Couples rule implementations to the semantic model interface and module tracking state.
- Requires maintenance of the central module registry whenever support for newly tracked packages is introduced.

## Alternatives

- Decentralized raw identifier string matching in individual rules (rejected)
  Rejected because: Duplicates parsing logic across rules and fails to resolve aliased imports reliably
  When valid: Valid only in standalone single-pass lexical scanners lacking semantic analysis infrastructure
- Unconditional abstract syntax tree traversal for all registered rules (rejected)
  Rejected because: Incurs prohibitive computational overhead by inspecting every syntax node regardless of import presence
  When valid: Valid when all rules apply universally to core language syntax rather than specific imported libraries

## Risks

- Omission of a module from the tracking registry causes dependent rules to silently skip violations.
  Mitigation: Maintain comprehensive test suites covering module registration across standard import forms.
  Owner: Core Engine Team
- Tightly coupled rule implementations complicate future internal refactoring of the semantic model.
  Mitigation: Expose high-level helper accessors on the checker interface to isolate internal bitflags.
  Owner: Architecture Working Group

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Access ruff_python_semantic::Modules through the semantic context provided by the checker before evaluating specific node ranges.
- Combine module presence guards with semantic qualified name matching to prevent false positives when local identifiers shadow library names.

## Continuation Context

Verify commands:

- Discover and run the workspace test suite from the repository build configuration to verify semantic rule evaluations.
- Execute the project static analysis and lint verification task defined in the workspace manifest.

Accept when:

- All rule implementations targeting external modules query ruff_python_semantic::Modules before performing abstract syntax tree traversal.
- The workspace test suite completes with zero failures across all rule test fixtures.
- Static analysis checks pass with zero reported violations on semantic rule code.

## Enforcement

- Verified by: Automated continuous integration test suites validating rule execution against test fixtures.
- Verified by: Peer code review verifying semantic query patterns prior to merging rule additions.
- Violation handling: Pull requests lacking required module presence queries are blocked from merging.
- Violation handling: Non-compliant rule implementations must be refactored to use the semantic module query interface.
- Exception process: Submit an architectural review request detailing why module-level gating is inapplicable for the specific rule.
- Exception process: Obtain explicit approval from the core analysis maintainers before merging non-gated rules.
