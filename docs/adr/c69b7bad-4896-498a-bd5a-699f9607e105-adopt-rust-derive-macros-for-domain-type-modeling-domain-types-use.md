# Adopt Rust Derive Macros for Domain Type Modeling: Domain Types Use

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Context

- The codebase uses Rust derive macros extensively across domain types in lib.rs, diagnostic.rs, parser.rs, and matcher.rs to generate standard trait implementations
- Domain types require consistent implementations of Clone, Debug, Default, and Deserialize traits for serialization, debugging, and value semantics
- The mdtest crate models testing domain concepts including diagnostics, code blocks, test suites, and matchers that need uniform behavior
- Standard library types (std::backtrace::BacktraceStatus, std::fmt::Display, std::ops::Deref) and external crates (ruff_db, ruff_source_file, colored::Colorize, serde::Deserialize) establish the modeling vocabulary
- The pattern appears in 4 files with 90.48% confidence, indicating systematic rather than ad-hoc usage

## Problem Statement

Domain types in the mdtest testing framework require consistent trait implementations for serialization, debugging, cloning, and default construction. Manual implementation of these traits is error-prone, verbose, and creates maintenance burden when domain models evolve. The codebase needs a standardized approach to derive common behaviors while maintaining type safety and compile-time guarantees.

## Decision

1. MUST: Domain types MUST use derive macros for standard traits (Clone, Debug, Default, Deserialize) rather than manual implementations

## Policy Block

- MUST Domain types MUST use derive macros for standard traits (Clone, Debug, Default, Deserialize) rather than manual implementations

In scope:
- Domain types in mdtest crate (diagnostics, code blocks, test suites, matchers, directives)
- Configuration structures requiring deserialization from external formats
- Value types requiring copy or clone semantics
- Types used in public API contracts requiring Debug for developer experience

Out of scope:
- Types with custom trait implementations requiring domain-specific behavior
- Types managing resources (file handles, database connections) where Drop semantics matter
- Types with invariants that cannot be maintained by derived Default implementations
- Performance-critical types where derived implementations introduce unacceptable overhead

Exceptions:
- EX-001: A domain type requires custom Debug formatting for security (e.g., redacting sensitive data) or usability (e.g., complex nested structures)
- EX-002: A type requires custom Clone implementation to manage reference counting or deep copy semantics

## Rationale

- Evidence shows systematic use of derive macros across 4 files (lib.rs, diagnostic.rs, parser.rs, matcher.rs) with consistent patterns for Clone, Debug, Default, and Deserialize
- The mdtest domain model integrates with ruff_db, ruff_source_file, and serde ecosystems that expect standard trait implementations
- Derive macros reduce boilerplate while maintaining Rust's compile-time guarantees for type safety and memory safety
- The 90.48% confidence and 4-file support count indicates this is an established architectural pattern rather than experimental usage

## Consequences

Positive:
- Reduced boilerplate code and maintenance burden for common trait implementations
- Compile-time verification that derived traits are correctly implemented for all fields
- Consistent behavior across domain types improves predictability and debugging
- Automatic updates when domain types evolve (adding/removing fields) without manual trait maintenance

Negative:
- Derived implementations may not match domain-specific requirements for complex types
- Debug output from derived implementations may be verbose or unsuitable for production logging
- Developers may over-rely on derives without considering whether Default or Clone semantics are appropriate
- Performance characteristics of derived implementations are not always transparent

## Alternatives

- Manual trait implementations for all domain types (rejected)
  Rejected because: Creates excessive boilerplate, maintenance burden, and inconsistency across the codebase. Evidence shows derive macros are already systematically adopted.
  When valid: When types require custom behavior that cannot be expressed through derives
- Custom derive macros for domain-specific traits (deferred)
  Rejected because: Not rejected, but no evidence of custom derives in the current codebase. Standard library and serde derives meet current needs.
  When valid: When domain-specific trait patterns emerge that require specialized code generation
- Builder pattern with manual construction for all types (rejected)
  Rejected because: Adds complexity without addressing the core need for standard trait implementations. Builders and derives serve different purposes and can coexist.
  When valid: For types with complex construction requirements or invariants that must be validated

## Risks

- Derived Default implementations may create invalid domain states if not all field combinations are valid
  Mitigation: Use constructor functions that enforce invariants rather than relying on Default::default() for types with constraints. Document when Default is not semantically meaningful.
  Owner: engineering team
- Derived Clone on large structures may introduce unexpected performance costs
  Mitigation: Profile clone-heavy code paths. Consider Arc or Rc for shared ownership instead of cloning large structures. Document clone costs in type definitions.
  Owner: engineering team
- Derived Debug may expose sensitive information in logs or error messages
  Mitigation: Implement custom Debug for types containing sensitive data. Use security-focused code review for diagnostic types.
  Owner: security review team

## Implementation Notes

- Use #[derive(Clone, Debug)] as the baseline for most domain types unless specific traits are not needed
- Add Deserialize derive for configuration types that need to be loaded from external sources (TOML, JSON, etc.)
- Consider Default derive only when zero-initialization makes semantic sense for the domain concept
- Document in code comments when a type intentionally does NOT derive a standard trait and why

## Continuation Context


Verify commands:
- grep -r '#\[derive(' crates/mdtest/src/ | grep -E '(Clone|Debug|Default|Deserialize)' | wc -l
- rg 'impl (Clone|Debug|Default) for' crates/mdtest/src/ --count
- cargo test --package mdtest -- --nocapture 2>&1 | grep -i 'derive'

Accept when:
- Grep shows derive macros are used for standard traits across domain types in mdtest crate
- Manual implementations of Clone, Debug, Default are minimal (less than 10% of types)
- All diagnostic and configuration types derive Debug and Deserialize respectively

## Enforcement

- Verified by: Code review checklist verifying derive usage for new domain types
- Verified by: Clippy lints detecting manual implementations that could use derives
- Verified by: CI pipeline grep checks counting derive usage vs manual implementations
- Violation handling: Code review feedback requesting derive macros for standard traits
- Violation handling: Architecture review for types with manual implementations to verify necessity
- Violation handling: Refactoring tickets created for legacy types not following the pattern
- Exception process: Document rationale in code comments explaining why derive is not used
- Exception process: Obtain code review approval from module owner
- Exception process: For security-sensitive custom Debug implementations, obtain security team review