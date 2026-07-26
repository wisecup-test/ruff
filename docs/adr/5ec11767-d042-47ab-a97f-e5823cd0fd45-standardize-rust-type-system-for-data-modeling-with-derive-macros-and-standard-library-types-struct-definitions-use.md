# Standardize Rust Type System for Data Modeling with Derive Macros and Standard Library Types: Struct Definitions Use

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate implements a testing framework that requires structured data models to represent test files, code blocks, diagnostics, and parser state across multiple modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs)
- Rust's type system and standard library provide native mechanisms for data modeling through derive macros (Clone, Debug, Default, Deserialize), standard collection types (Cow, Range), and trait implementations that eliminate the need for external modeling frameworks
- The codebase demonstrates consistent use of std::ops types (Deref, Range), std::borrow::Cow for efficient string handling, and serde::Deserialize for serialization, indicating a deliberate choice to leverage Rust's native type system
- Integration with ruff_db, ruff_source_file, and ruff_text_size libraries requires compatible type definitions that align with Rust's standard library conventions for text ranges, file paths, and diagnostic representations

## Problem Statement

The mdtest testing framework requires a consistent approach to data modeling across multiple modules that handle test parsing, diagnostic matching, and snapshot management. Without standardized modeling conventions, type definitions become inconsistent, interoperability with external libraries (ruff_db, ruff_source_file) becomes fragile, and the cognitive overhead of understanding data structures increases across the codebase.

## Decision

1. MUST: Struct definitions MUST use derive macros to implement standard traits where applicable, including Clone, Debug, Default, and serde::Deserialize for serializable types

## Policy Block

- MUST Struct definitions MUST use derive macros to implement standard traits where applicable, including Clone, Debug, Default, and serde::Deserialize for serializable types

## Rationale

- Evidence shows consistent use of derive macros across all four analyzed files (lib.rs, diagnostic.rs, parser.rs, matcher.rs), with derive(Clone, Debug, Default, Deserialize) appearing as the standard pattern for data structures
- The pattern achieves 90.48% confidence across 4 files, indicating strong consistency in modeling style choices throughout the mdtest crate
- Standard library types (std::ops::Range, std::borrow::Cow, std::ops::Deref) appear repeatedly in use statements, demonstrating deliberate preference for native Rust types over custom abstractions
- Integration with ruff_db ecosystem libraries (ruff_text_size::TextRange, ruff_source_file::OneIndexed) establishes external compatibility requirements that reinforce the use of standard type conventions

## Consequences

Positive:
- Type definitions remain consistent and predictable across the codebase, reducing cognitive overhead for developers working across multiple modules
- Automatic trait implementations via derive macros eliminate boilerplate code and reduce maintenance burden
- Compatibility with ruff ecosystem libraries is maintained through consistent use of shared type definitions (TextRange, OneIndexed)
- Memory efficiency is optimized through strategic use of Cow types for string handling in parser and matcher components

Negative:
- Dependency on external crate conventions (ruff_text_size, ruff_source_file) creates coupling that may complicate future refactoring
- Derive macro limitations may require manual trait implementations for complex types with specialized behavior
- Standard library types may not provide domain-specific semantics that custom types could encode (e.g., Range vs. TextSpan with validation)

## Alternatives

- Implement custom data modeling types with domain-specific semantics and validation logic (rejected)
  Rejected because: Evidence shows no custom type wrappers; all modules consistently use standard library types directly, indicating this approach was considered and rejected in favor of simplicity and ecosystem compatibility
  When valid: When domain-specific invariants require enforcement at the type level that standard library types cannot express
- Use external data modeling frameworks (e.g., typed-builder, bon) for structured type construction (rejected)
  Rejected because: No evidence of builder pattern libraries in the detected dependencies; derive macros with Default trait provide sufficient construction patterns for the observed use cases
  When valid: When complex construction logic with validation is required for data models with many optional fields
- Manual trait implementations without derive macros for full control over behavior (rejected)
  Rejected because: Evidence shows consistent use of derive macros across all analyzed files, indicating preference for automated implementations over manual control
  When valid: When trait implementations require custom logic that cannot be expressed through derive macro attributes

## Risks

- Breaking changes in ruff ecosystem libraries (ruff_text_size, ruff_source_file) could require widespread type definition updates across the codebase
  Mitigation: Pin dependency versions and establish integration tests that verify type compatibility at module boundaries; monitor upstream changelogs for breaking changes
  Owner: engineering team
- Over-reliance on derive macros may obscure performance characteristics of trait implementations, particularly for Clone on large nested structures
  Mitigation: Profile memory allocation patterns in hot paths; consider manual implementations or Rc/Arc for large shared data structures if cloning overhead becomes significant
  Owner: engineering team
- Standard library types lack domain-specific validation, potentially allowing invalid state construction (e.g., Range with start > end)
  Mitigation: Implement constructor functions or builder methods that validate invariants before constructing types; document preconditions in type-level documentation
  Owner: engineering team

## Implementation Notes

- When defining new data models, start with derive(Clone, Debug) as baseline traits, adding Default for types with sensible defaults and Deserialize for configuration or serialization needs
- Use std::borrow::Cow<'a, str> for string fields in parser and matcher contexts where input may be borrowed from source text or owned after transformation
- Prefer ruff_text_size::TextRange over std::ops::Range<usize> for any position or span types that interact with ruff ecosystem libraries to maintain type compatibility
- Access collections using standard iterator methods (.iter(), .get()) rather than implementing custom accessor traits, as evidenced by consistent patterns in parser.rs and matcher.rs

## Continuation Context


Verify commands:
- grep -r 'derive.*Clone.*Debug' crates/mdtest/src/ | wc -l
- grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l
- grep -r 'use std::borrow::Cow' crates/mdtest/src/ | wc -l
- grep -r 'ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

Accept when:
- All data model structs in mdtest crate use derive macros for at least Clone and Debug traits
- Text position and range types consistently use ruff_text_size::TextRange and ruff_source_file::OneIndexed rather than raw numeric types
- Collection access patterns use standard library iterator methods (.iter(), .get()) without custom accessor trait implementations

## Enforcement

- Verified by: Code review checklist requiring derive macro usage for new struct definitions
- Verified by: Clippy lints configured to warn on manual trait implementations where derive macros are applicable
- Verified by: Integration tests verifying type compatibility with ruff ecosystem libraries at module boundaries
- Violation handling: Pull requests introducing custom types without justification are flagged during code review
- Violation handling: CI pipeline fails if new struct definitions lack derive(Debug) at minimum
- Violation handling: Architecture review required for any proposal to introduce custom wrapper types around standard library primitives
- Exception process: Document technical justification for custom implementations in type-level documentation comments
- Exception process: Obtain approval from module maintainer when performance profiling demonstrates derive macro overhead
- Exception process: Create tracking issue for any exception granted to evaluate whether pattern should become standard practice