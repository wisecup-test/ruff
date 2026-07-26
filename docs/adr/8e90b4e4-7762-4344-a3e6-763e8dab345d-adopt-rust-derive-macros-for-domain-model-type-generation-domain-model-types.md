# Adopt Rust Derive Macros for Domain Model Type Generation: Domain Model Types

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Context

- The codebase uses Rust's derive macro system extensively across mdtest crate modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) to generate trait implementations for domain types
- Standard library types (std::backtrace::BacktraceStatus, std::fmt::Display, std::ops::Deref, std::borrow::Cow, std::cmp::Ordering) and external crates (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, colored, camino, serde) are imported to support type definitions
- The parser.rs module explicitly uses derive(Clone, Debug, Default, Deserialize) and serde::Deserialize for configuration and data structures
- Domain modeling requires consistent serialization, debugging, cloning, and comparison capabilities across diagnostic, parsing, and matching components
- The pattern appears in 4 files with 90.48% confidence, indicating systematic adoption rather than isolated usage

## Problem Statement

Domain types in the mdtest testing framework require consistent trait implementations (Debug, Clone, Display, Deserialize, etc.) across multiple modules. Manual implementation of these traits is error-prone, verbose, and creates maintenance burden when type definitions evolve. A standardized approach to generating boilerplate trait implementations is needed to ensure consistency and reduce cognitive overhead.

## Decision

1. MUST: Domain model types MUST use Rust derive macros to generate standard trait implementations (Clone, Debug, Default, PartialEq, Eq, Hash) rather than manual implementations

## Policy Block

- MUST Domain model types MUST use Rust derive macros to generate standard trait implementations (Clone, Debug, Default, PartialEq, Eq, Hash) rather than manual implementations

In scope:
- All struct and enum types in the mdtest crate modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs)
- Configuration types requiring deserialization from external formats
- Diagnostic and error types requiring Debug and Display formatting
- Data structures used in test parsing and matching logic

Out of scope:
- Trait implementations requiring custom business logic or validation
- Types with complex lifetime parameters where derive macros produce incorrect bounds
- Foreign types from external crates that cannot be modified
- Performance-critical types where manual implementation provides measurable optimization

Exceptions:
- EXC-001: A type requires custom trait implementation due to complex invariants or business rules that derive macros cannot express
- EXC-002: Derive macro generates incorrect trait bounds for types with complex generic parameters or lifetimes

## Rationale

- Evidence shows systematic use of derive macros across 4 files in the mdtest crate, with explicit derive(Clone, Debug, Default, Deserialize) in parser.rs, indicating established practice
- The pattern reduces boilerplate code and ensures consistent trait implementations across diagnostic, parsing, and matching components
- Integration with serde::Deserialize enables declarative configuration parsing without manual deserialization logic
- Standard library types (std::ops::Deref, std::fmt::Display, std::borrow::Cow) are imported alongside derive usage, suggesting a layered approach where derives handle common cases and manual implementations handle specialized formatting

## Consequences

Positive:
- Reduced code verbosity and maintenance burden by eliminating manual trait implementations for standard behaviors
- Consistent trait implementations across domain types prevent subtle bugs from implementation variations
- Faster development velocity when adding new domain types or modifying existing ones
- Improved code readability by making trait capabilities explicit in type definitions

Negative:
- Derive macros can generate suboptimal implementations for performance-critical types
- Complex generic types may require manual trait bounds adjustments when derive macros infer incorrect constraints
- Debugging derive macro errors can be challenging due to generated code opacity
- Team members must understand derive macro semantics and limitations to use them correctly

## Alternatives

- Manual trait implementations for all domain types (rejected)
  Rejected because: Manual implementations create maintenance burden, increase code verbosity, and introduce risk of inconsistent behavior across similar types. Evidence shows the codebase has already moved away from this approach.
  When valid: Only for types requiring custom business logic or performance optimization
- Procedural macros for custom derive behavior (deferred)
  Rejected because: Standard derive macros meet current needs. Custom procedural macros add complexity and compilation overhead without clear benefit given the evidence.
  When valid: If domain-specific trait generation patterns emerge that standard derives cannot express
- Builder pattern with trait object composition (rejected)
  Rejected because: Builder pattern addresses construction, not trait implementation. Evidence shows derive macros are used for trait generation, not object construction patterns.
  When valid: For complex object construction with many optional parameters

## Risks

- Derive macros may generate inefficient implementations for large types or hot code paths, impacting performance
  Mitigation: Profile performance-critical types and provide manual implementations where benchmarks show measurable improvement. Document performance rationale in code comments.
  Owner: Engineering team
- Complex generic types with lifetimes may produce compiler errors or incorrect trait bounds when using derive macros
  Mitigation: Establish exception process for manual implementations when derive macros fail. Maintain examples of problematic patterns in documentation.
  Owner: Engineering team
- Over-reliance on derive macros may lead to inappropriate trait implementations where custom logic is semantically required
  Mitigation: Code review process must verify that derived traits match domain semantics. Provide training on when manual implementation is appropriate.
  Owner: Engineering team

## Implementation Notes

- Start with derive(Debug, Clone) for all new domain types unless there is a specific reason to omit them
- Add serde::Deserialize/Serialize derives for types that cross serialization boundaries (configuration, API responses, test fixtures)
- Use #[derive(Default)] for types with sensible zero-value defaults to enable builder patterns and test fixtures
- When derive macros produce compiler errors with generic types, manually implement the trait with explicit bounds and document the reason

## Continuation Context


Verify commands:
- grep -r "#\[derive(" crates/mdtest/src/ | wc -l
- grep -r "impl.*Debug.*for" crates/mdtest/src/ | grep -v "// custom" | wc -l
- cargo clippy -- -W clippy::missing_derive

Accept when:
- At least 80% of domain types use derive macros for standard traits (Debug, Clone, PartialEq)
- Manual trait implementations include inline comments explaining why derive macros are insufficient
- All configuration types use serde derive macros for serialization

## Enforcement

- Verified by: Code review checklist verifying derive macro usage on new types
- Verified by: Clippy lint (clippy::missing_derive) enabled in CI pipeline
- Verified by: Automated grep checks in CI counting derive usage vs manual implementations
- Violation handling: CI pipeline fails if clippy::missing_derive warnings are present
- Violation handling: Code review blocks merge if manual implementations lack justification comments
- Violation handling: Quarterly audit of manual implementations to identify candidates for conversion to derive macros
- Exception process: Developer documents reason for manual implementation in inline comment
- Exception process: Code reviewer approves exception based on technical justification (performance, correctness, compiler limitations)
- Exception process: Exception is recorded in code review discussion for future reference