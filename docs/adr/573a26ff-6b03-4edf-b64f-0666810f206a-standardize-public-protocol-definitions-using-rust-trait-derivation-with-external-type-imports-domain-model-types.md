# Standardize Public Protocol Definitions Using Rust Trait Derivation with External Type Imports: Domain Model Types

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase uses Rust's derive macro system to generate protocol implementations for domain types in diagnostic.rs and assertion.rs modules within the mdtest crate
- Domain models import standardized types from external crates (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia, smallvec) to establish consistent type boundaries across the system
- The pattern coordinates diagnostic range tracking (diagnostic_range.start(), ranged_assertion.start(), next_pragma.start()) with structured type imports from the ruff ecosystem
- Standard library types (std::ops::Deref, std::ops::Range, std::str::FromStr) are composed with domain-specific types to create public protocol interfaces
- The facet api.public.protocols indicates these types form the contract layer between domain logic and external consumers

## Problem Statement

Domain models require consistent, type-safe public interfaces that can be validated, traced, and composed across module boundaries. Without standardized protocol definitions using external type imports and trait derivation, domain types become inconsistent, difficult to test, and prone to validation gaps at API boundaries.

## Decision

1. MUST: Domain model types MUST import standardized types from established external crates (ruff_db, ruff_source_file, ruff_text_size) rather than defining custom equivalents

## Policy Block

- MUST Domain model types MUST import standardized types from established external crates (ruff_db, ruff_source_file, ruff_text_size) rather than defining custom equivalents

In scope:
- All domain model types in the mdtest crate (diagnostic.rs, assertion.rs)
- Public API types that expose diagnostic, range, or position information
- Types that implement protocols for external consumption or testing frameworks
- Domain models that require serialization, validation, or tracing capabilities

Out of scope:
- Internal implementation types that are not exposed as public APIs
- Performance-critical types where custom implementations provide measurable benefits
- Types that predate the ruff ecosystem and have established external consumers
- Third-party crate types that cannot be modified

## Rationale

- The evidence shows consistent import patterns across diagnostic.rs and assertion.rs, indicating deliberate architectural coordination using the ruff ecosystem's type system
- Using derive macros reduces boilerplate and ensures protocol implementations remain consistent as domain models evolve
- Standardized external types (TextRange, OneIndexed, Diagnostic) create clear contract boundaries that enable testing, mocking, and validation as evidenced by the testing.mocking and security.input_validation facet detections
- The pattern supports observability (obs.tracing facet) through structured range tracking methods (start()) that depend on consistent type definitions

## Consequences

Positive:
- Domain models gain consistent, type-safe interfaces that can be validated at compile time
- External type imports establish clear dependency boundaries and enable ecosystem interoperability with the ruff toolchain
- Derive macros reduce maintenance burden and ensure protocol implementations stay synchronized
- Standardized range and diagnostic types enable consistent tracing and error reporting across the codebase

Negative:
- Strong coupling to the ruff ecosystem creates migration risk if those crates change their public APIs
- Derive macro limitations may require manual implementations for complex protocol requirements
- External type dependencies increase compilation time and binary size
- Teams must learn the ruff ecosystem's type conventions rather than using custom domain-specific types

## Alternatives

- Define custom domain types without external dependencies and implement all protocols manually (rejected)
  Rejected because: Evidence shows the codebase has already standardized on ruff ecosystem types; custom types would fragment the API surface and lose interoperability with existing tooling
  When valid: Valid only for greenfield projects with no existing ruff ecosystem integration
- Use trait objects (dyn Trait) instead of concrete imported types for protocol definitions (rejected)
  Rejected because: Trait objects introduce runtime overhead and prevent compile-time optimization; the evidence shows concrete types (TextRange, OneIndexed) are used directly
  When valid: Valid when protocol implementations must be swapped at runtime or loaded dynamically
- Implement protocols using procedural macros instead of derive macros for greater control (deferred)
  Rejected because: Not rejected; may be necessary for complex protocols that derive cannot handle
  When valid: Valid when derive macro limitations prevent required protocol implementations

## Risks

- Breaking changes in ruff ecosystem crates (ruff_db, ruff_source_file, ruff_text_size) could cascade to all domain models
  Mitigation: Pin ruff crate versions in Cargo.toml and establish a controlled upgrade process with integration testing before adopting new versions
  Owner: engineering team
- Derive macro limitations may force manual protocol implementations that diverge from the standard pattern
  Mitigation: Document cases where manual implementations are required and establish code review checkpoints to ensure consistency
  Owner: engineering team
- New team members unfamiliar with the ruff ecosystem may struggle to understand domain model protocols
  Mitigation: Create onboarding documentation explaining the ruff type system and provide examples of common protocol patterns
  Owner: engineering team

## Implementation Notes

- When creating new domain models, start by importing required types from ruff_db, ruff_source_file, and ruff_text_size before defining struct fields
- Use #[derive(Debug, Clone, PartialEq)] as a baseline for domain types; add additional derives (Serialize, Deserialize) as needed for protocol requirements
- For range tracking, always use TextRange and access via .start() and .end() methods as shown in the evidence (diagnostic_range.start(), ranged_assertion.start())
- When composing std::ops traits with domain types, implement Deref to enable ergonomic access patterns while maintaining type safety

## Continuation Context


Verify commands:
- grep -r 'use ruff_db::diagnostic::Diagnostic' crates/mdtest/src/ | wc -l
- grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l
- cargo check --package mdtest 2>&1 | grep -c 'error' || echo '0'

Accept when:
- All domain model files in crates/mdtest/src/ import standardized types from ruff ecosystem crates
- Grep commands show consistent usage of TextRange and Diagnostic types across diagnostic.rs and assertion.rs
- Cargo check passes with zero compilation errors for the mdtest package

## Enforcement

- Verified by: Automated CI checks using grep patterns to verify ruff ecosystem type imports
- Verified by: Cargo clippy lints configured to warn on custom range or diagnostic type definitions
- Verified by: Code review checklist requiring verification of derive macro usage on new domain types
- Violation handling: CI pipeline fails if domain types do not import required ruff ecosystem types
- Violation handling: Pull requests introducing custom equivalents of TextRange or Diagnostic are blocked pending architectural review
- Violation handling: Quarterly audits identify domain types missing standard protocol implementations
- Exception process: Document the technical justification for custom types in ADR format
- Exception process: Obtain approval from two senior engineers familiar with the ruff ecosystem
- Exception process: Add inline comments explaining why standard types cannot be used
- Exception process: Register exception in architecture decision log with expiration date for review