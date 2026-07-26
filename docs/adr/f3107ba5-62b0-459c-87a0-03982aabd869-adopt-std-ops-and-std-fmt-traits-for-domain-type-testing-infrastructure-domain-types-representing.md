# Adopt std::ops and std::fmt Traits for Domain Type Testing Infrastructure: Domain Types Representing

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate implements a markdown-based testing framework that requires precise control over diagnostic formatting, range manipulation, and type comparison operations
- Domain types representing test diagnostics, code blocks, and parser state require consistent trait implementations for Display, Write, Deref, Range, and Hash operations
- Testing infrastructure needs to mock and validate behavior of domain types across file parsing, diagnostic matching, and snapshot comparison workflows
- The codebase uses std::ops traits (Deref, Range) and std::fmt traits (Display, Write, Formatter, LowerHex) to enable operator overloading and custom formatting for domain types
- Evidence shows consistent use of std::backtrace::BacktraceStatus, std::borrow::Cow, std::cmp::Ordering, and std::sync::LazyLock across testing.mocking facet implementations

## Problem Statement

Domain types in the mdtest testing framework require standardized trait implementations to support range operations, formatting, comparison, and deref behavior, but without a consistent pattern these implementations become ad-hoc and difficult to test, leading to inconsistent behavior across diagnostic matching, parser state management, and snapshot validation workflows.

## Decision

1. MUST: Domain types representing ranges, offsets, or positions MUST implement std::ops::Range or std::ops::Deref traits to enable consistent range manipulation and start() method access

## Policy Block

- MUST Domain types representing ranges, offsets, or positions MUST implement std::ops::Range or std::ops::Deref traits to enable consistent range manipulation and start() method access

In scope:
- Domain types in crates/mdtest/src/lib.rs, crates/mdtest/src/diagnostic.rs, crates/mdtest/src/parser.rs, and crates/mdtest/src/matcher.rs
- Types representing diagnostics, code blocks, parser state, test files, and matcher results
- Range and offset types used for text position tracking and manipulation
- Types used in snapshot comparison, diagnostic filtering, and test execution workflows

Out of scope:
- External library types from ruff_db, ruff_source_file, ruff_text_size, or ruff_python_ast
- Third-party types from camino, colored, or serde crates
- Types in other crates outside the mdtest testing framework
- Runtime configuration or environment variable handling logic

## Rationale

- The evidence shows consistent use of std::ops and std::fmt traits across 4 files with 90.48% confidence, indicating an established pattern rather than isolated usage
- Range manipulation operations (start(), token_range()) appear repeatedly in diagnostic.rs, parser.rs, and matcher.rs, demonstrating the need for standardized range trait implementations
- The testing.mocking facet detection correlates with use of std::backtrace::BacktraceStatus, std::borrow::Cow, and std::ops traits, suggesting these traits enable testable domain type design
- Consistent derive annotations (Clone, Debug, Default, Deserialize) across domain types indicate intentional trait-based design for testing infrastructure

## Consequences

Positive:
- Domain types gain consistent operator overloading and formatting behavior, reducing boilerplate and improving code readability
- Testing infrastructure can rely on standard trait implementations for mocking, comparison, and assertion operations
- Range and offset manipulation becomes type-safe and composable through std::ops traits
- Memory efficiency improves through strategic use of Cow for borrowed/owned string data in test scenarios

Negative:
- Trait implementation overhead increases initial development time for new domain types
- Complex trait bounds may reduce compile-time performance and increase error message complexity
- Overuse of Cow types can obscure ownership semantics and complicate lifetime reasoning
- LazyLock usage introduces potential for initialization panics if not carefully managed

## Alternatives

- Use newtype wrappers around primitive types (usize, String) without custom trait implementations (rejected)
  Rejected because: Evidence shows extensive use of start() methods and range operations that require trait implementations; primitive wrappers would not support these operations without manual method definitions
  When valid: For simple domain types that only need type safety without operator overloading or custom formatting
- Implement custom trait hierarchy specific to mdtest domain (e.g., Rangeable, Formattable) instead of using std traits (rejected)
  Rejected because: Custom traits would not integrate with Rust ecosystem tooling, standard library algorithms, or third-party crates expecting std::ops and std::fmt implementations
  When valid: When domain-specific semantics cannot be expressed through standard library traits
- Use procedural macros to auto-generate trait implementations based on struct field annotations (deferred)
  Rejected because: Not rejected; could complement this approach by reducing boilerplate, but evidence does not show existing macro usage in this pattern
  When valid: When trait implementation patterns become highly repetitive and a derive macro would reduce maintenance burden

## Risks

- Trait implementation inconsistencies across domain types could lead to unexpected behavior in range operations or formatting
  Mitigation: Establish trait implementation tests that verify consistent behavior across all domain types; use property-based testing for trait laws
  Owner: engineering team
- Overuse of Cow types may introduce unnecessary complexity and make ownership semantics unclear
  Mitigation: Document clear guidelines for when to use Cow vs owned/borrowed types; prefer owned or borrowed unless profiling shows allocation overhead
  Owner: engineering team
- LazyLock initialization failures could cause runtime panics in testing infrastructure
  Mitigation: Ensure LazyLock initialization functions are infallible or use Result-returning alternatives; add initialization tests
  Owner: engineering team

## Implementation Notes

- When implementing new domain types, start with derive(Clone, Debug) and add std::ops or std::fmt traits only when specific operations (range manipulation, custom formatting) are needed
- For types representing text positions or ranges, implement Deref to the underlying range type to enable start() and end() method access
- Use Cow<'_, str> for string fields that are frequently borrowed from source text but occasionally need owned copies for test snapshots
- When implementing Hash, ensure consistency with PartialEq and Eq implementations to maintain hash map invariants

## Continuation Context


Verify commands:
- grep -r "impl.*std::ops" crates/mdtest/src/ | wc -l
- grep -r "impl.*std::fmt" crates/mdtest/src/ | wc -l
- grep -r "derive.*Debug" crates/mdtest/src/ | wc -l
- cargo test --package mdtest --lib -- --test-threads=1

Accept when:
- At least 3 domain types in mdtest implement std::ops traits (Range, Deref) for range manipulation
- At least 3 domain types implement std::fmt traits (Display, Write, Formatter) for custom formatting
- All domain types used in hash-based collections implement both Hash and Eq traits
- All mdtest unit tests pass, confirming trait implementations support testing workflows

## Enforcement

- Verified by: Code review verification that new domain types implement appropriate std::ops and std::fmt traits
- Verified by: CI pipeline runs cargo clippy to detect missing trait implementations for types used in operations requiring those traits
- Verified by: Unit tests verify trait implementation behavior for all domain types
- Violation handling: PR comments requesting trait implementations for domain types that use operations requiring those traits
- Violation handling: Clippy warnings escalated to errors for missing trait implementations on types used in trait-bounded contexts
- Violation handling: Test failures when domain types lack required traits for comparison, formatting, or range operations
- Exception process: Document in code comments why a domain type does not implement expected traits (e.g., semantic reasons, external type constraints)
- Exception process: Obtain approval from mdtest crate maintainers for domain types that deviate from trait implementation patterns
- Exception process: Add suppression annotations with justification for clippy warnings when trait implementation is intentionally omitted