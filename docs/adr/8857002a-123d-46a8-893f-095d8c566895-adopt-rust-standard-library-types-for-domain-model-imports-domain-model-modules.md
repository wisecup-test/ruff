# Adopt Rust Standard Library Types for Domain Model Imports: Domain Model Modules

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase demonstrates consistent use of Rust standard library types (std::ops, std::fmt, std::borrow, std::cmp, std::sync) across domain modeling modules in the mdtest crate
- Domain models in lib.rs, diagnostic.rs, parser.rs, and matcher.rs all import standard library types for core data modeling primitives rather than custom abstractions
- The pattern emerges from Rust's idiomatic approach where standard library traits (Display, Write, Deref, Range, Cow, Ordering) provide composable building blocks for domain types
- External dependencies (ruff_db, ruff_source_file, ruff_text_size, colored, camino, serde) are layered on top of standard library foundations rather than replacing them

## Problem Statement

Domain modeling requires consistent type choices for representing ranges, formatting, borrowing semantics, and comparison operations. Without standardized import patterns, teams may introduce inconsistent abstractions that reduce interoperability and increase cognitive load when navigating domain models across modules.

## Decision

1. MUST: Domain model modules MUST import Rust standard library types (std::ops, std::fmt, std::borrow, std::cmp) for core data modeling primitives before introducing custom abstractions

## Policy Block

- MUST Domain model modules MUST import Rust standard library types (std::ops, std::fmt, std::borrow, std::cmp) for core data modeling primitives before introducing custom abstractions

In scope:
- All modules under crates/mdtest/src/ that define domain models, diagnostics, parsers, or matchers
- New domain modeling code in Rust projects using the ruff_db ecosystem
- Type definitions that represent core business entities, value objects, or domain services

Out of scope:
- External API boundary types that must conform to third-party serialization formats
- Performance-critical code where custom types demonstrably outperform standard library equivalents
- FFI boundaries where C-compatible types are required

Exceptions:
- EXC-001: A domain model requires specialized range semantics not provided by std::ops::Range (e.g., half-open intervals with custom step functions)

## Rationale

- The evidence shows 4 files with 90.48% confidence all importing std::ops, std::fmt, std::borrow, and std::cmp types, indicating an established pattern rather than isolated usage
- Rust's standard library traits provide zero-cost abstractions that integrate with the language's type system, enabling compiler optimizations and trait-based polymorphism
- Consistent use of standard library types reduces onboarding friction as developers can rely on familiar semantics documented in the Rust standard library
- The pattern aligns with Rust ecosystem conventions where standard library types serve as the lingua franca for interoperability between crates

## Consequences

Positive:
- Improved interoperability between domain models and third-party crates that expect standard library types
- Reduced cognitive load for developers familiar with Rust idioms, as standard library types have well-documented semantics
- Better compiler optimization opportunities through use of zero-cost abstractions in std
- Simplified testing through use of standard traits that integrate with testing frameworks

Negative:
- Potential lock-in to Rust standard library semantics if future requirements demand specialized behavior not supported by std types
- Learning curve for developers unfamiliar with Rust's trait system and standard library conventions
- Possible verbosity in import statements when multiple std submodules are required
- Limited flexibility to optimize for domain-specific use cases where standard library types may be overly general

## Alternatives

- Define custom domain-specific types for all modeling primitives (custom Range, custom Display, custom Cow equivalents) (rejected)
  Rejected because: Custom types would sacrifice interoperability with the Rust ecosystem, increase maintenance burden, and duplicate well-tested standard library functionality without clear benefit
  When valid: When domain semantics fundamentally differ from standard library types and the cost of impedance mismatch exceeds the cost of custom implementation
- Use external crate abstractions (e.g., derive_more, smart-default) as primary modeling primitives instead of std (rejected)
  Rejected because: External crates add dependency weight and version churn risk, while std types are stable and guaranteed available in all Rust environments
  When valid: When external crates provide significant ergonomic improvements for complex derive scenarios not covered by std
- Mix standard library types with custom types on a case-by-case basis without standardization (rejected)
  Rejected because: Inconsistent type choices across modules create cognitive overhead and reduce code navigability, as evidenced by the current codebase's consistent std usage
  When valid: Never; consistency in foundational type choices is critical for maintainability

## Risks

- Future domain requirements may necessitate behavior incompatible with std library type semantics, requiring costly refactoring
  Mitigation: Document exception process for custom types and conduct architecture review before introducing non-std primitives. Monitor for repeated workarounds that signal semantic mismatch.
  Owner: Engineering team
- Over-reliance on std types may lead to suboptimal performance in hot paths where specialized types could reduce allocations or improve cache locality
  Mitigation: Profile performance-critical code paths and document exceptions for custom types when benchmarks demonstrate measurable improvement. Use std types as default until profiling proves otherwise.
  Owner: Engineering team
- Developers unfamiliar with Rust's trait system may misuse std types (e.g., incorrect Cow usage leading to unnecessary clones)
  Mitigation: Provide code examples and documentation for common std type patterns in domain modeling. Include linting rules to catch common misuse patterns.
  Owner: Engineering team

## Implementation Notes

- Start new domain model files with a standard import block: use std::{borrow::Cow, cmp::Ordering, fmt::{Display, Formatter, Write}, ops::{Deref, Range}}
- Use derive(Clone, Debug) on domain structs by default; add Default, PartialEq, Eq, PartialOrd, Ord as semantically appropriate
- Prefer std::borrow::Cow<'_, str> over String for domain fields that are frequently borrowed but occasionally owned
- Implement Display trait for domain types that have canonical string representations; use Debug for diagnostic output only
- When representing text ranges or offsets, use std::ops::Range<usize> or ruff_text_size::TextRange (which wraps std types) for consistency with the ruff ecosystem

## Continuation Context


Verify commands:
- grep -r "use std::" crates/mdtest/src/*.rs | grep -E "(ops|fmt|borrow|cmp)" | wc -l
- rg "^use std::(ops|fmt|borrow|cmp)" crates/mdtest/src/ --count
- cargo clippy -- -W clippy::use_self -W clippy::missing_trait_methods

Accept when:
- All domain model files in crates/mdtest/src/ contain at least one import from std::{ops, fmt, borrow, or cmp}
- Grep verification commands return non-zero counts indicating presence of standard library imports
- Clippy passes without warnings about missing standard trait implementations on public domain types

## Enforcement

- Verified by: Code review checklist requiring std library type usage for new domain models
- Verified by: Automated grep/ripgrep checks in CI pipeline verifying presence of std imports in domain modeling modules
- Verified by: Clippy lints enforcing derive macro usage and standard trait implementations
- Violation handling: CI pipeline fails if new domain model files lack std library imports for core primitives
- Violation handling: Code review blocks merge if custom types are introduced without architecture review approval
- Violation handling: Quarterly audit of domain modeling code to identify inconsistent type usage patterns
- Exception process: Submit architecture review request documenting why std types are insufficient for the use case
- Exception process: Provide benchmarks or semantic analysis demonstrating clear benefit of custom types
- Exception process: Document approved exceptions in module-level comments with rationale and maintenance owner