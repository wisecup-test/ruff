# Standardize Rust derive Macros for Domain Model Type Generation: Domain Types Used

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate implements a testing framework that processes markdown files containing Python code blocks, requiring structured domain models to represent test suites, code blocks, diagnostics, and parser state
- Rust derive macros (Clone, Debug, Default, Deserialize) appear consistently across lib.rs, diagnostic.rs, parser.rs, and matcher.rs to generate boilerplate implementations for domain types
- The codebase integrates with ruff_db, ruff_python_ast, ruff_source_file, and serde ecosystems, requiring types that support cloning, debugging, deserialization, and default initialization
- Tracing and profiling operations (range.start(), diagnostic_range.start(), token_range()) require domain types that can be efficiently copied and inspected during observability workflows

## Problem Statement

Domain models in the mdtest testing framework must support cloning for snapshot operations, debugging for diagnostic output, default initialization for parser state, and deserialization for configuration loading, while maintaining consistency across modules that handle test execution, diagnostic matching, and markdown parsing.

## Decision

1. MUST_NOT: Domain types used in range calculations (start(), token_range()) MUST_NOT implement Copy unless the type is trivially copyable to avoid hidden performance costs

## Policy Block

- MUST_NOT Domain types used in range calculations (start(), token_range()) MUST_NOT implement Copy unless the type is trivially copyable to avoid hidden performance costs

In scope:
- Domain model types in crates/mdtest/src/*.rs modules
- Types representing test suites, code blocks, diagnostics, parser state, and matcher results
- Configuration structures loaded from markdown directives
- Types passed to ruff_db, ruff_python_ast, and ruff_source_file APIs

Out of scope:
- Foreign types from ruff_db, ruff_python_ast, ruff_source_file, and std library
- Trait implementations manually written for custom behavior
- Types that require specialized Clone or Debug implementations for performance or security reasons

Exceptions:
- EXC-001: A domain type contains non-cloneable resources (file handles, database connections) that require manual lifecycle management

## Rationale

- Evidence shows derive macros appear in domain.modeling_style facet across all 4 files (lib.rs, diagnostic.rs, parser.rs, matcher.rs) with 90.48% significance, indicating systematic adoption
- The pattern enables integration with Rust ecosystem libraries (serde for deserialization, std::fmt for debugging) while maintaining zero-cost abstractions
- Tracing operations (range.start(), diagnostic_range.start()) require types that can be efficiently passed to observability APIs without manual boilerplate
- Derive macros reduce maintenance burden and ensure consistent behavior across domain models used in test execution, diagnostic matching, and snapshot comparison

## Consequences

Positive:
- Eliminates boilerplate code for common trait implementations, reducing lines of code and maintenance surface area
- Ensures consistent Clone, Debug, and Default behavior across domain models used in tracing and diagnostic workflows
- Enables seamless integration with serde ecosystem for configuration deserialization from markdown directives
- Supports efficient snapshot operations and diagnostic filtering through derived Clone implementations

Negative:
- Derived implementations may not be optimal for types with complex internal structure or large nested data
- Debug output from derived implementations may expose internal details not suitable for production logging
- Automatic Clone derivation can hide expensive deep-copy operations in types with nested collections
- Requires careful consideration when adding new fields to ensure derived traits remain appropriate

## Alternatives

- Manually implement Clone, Debug, Default, and Deserialize for each domain type (rejected)
  Rejected because: Manual implementations increase maintenance burden and risk inconsistent behavior across 4+ modules with 90.48% pattern adoption
  When valid: When domain types require specialized behavior (e.g., custom Debug output that redacts sensitive data, Clone that performs shallow copies)
- Use newtype wrappers around foreign types to avoid deriving traits on domain models (rejected)
  Rejected because: Adds indirection and complexity without addressing the need for consistent trait implementations across test execution workflows
  When valid: When wrapping foreign types from ruff_db or ruff_python_ast that cannot be modified
- Adopt a builder pattern for domain model construction instead of Default derivation (deferred)
  Rejected because: Builder pattern provides better API ergonomics but requires more upfront design; can be adopted incrementally for complex types
  When valid: For domain types with many optional fields or complex initialization requirements (e.g., TestSuite, CodeBlock)

## Risks

- Derived Clone implementations may perform expensive deep copies on types with nested Vec or HashMap fields, impacting performance in hot paths (diagnostic filtering, snapshot comparison)
  Mitigation: Profile clone operations in test execution workflows; consider Arc or Cow for large immutable data structures
  Owner: mdtest module maintainers
- Derived Debug implementations may expose internal implementation details in tracing::error! output, leaking information in production logs
  Mitigation: Review Debug output for sensitive data; implement custom Debug for types containing file paths or user input
  Owner: security review team
- Adding new fields to domain types may inadvertently change derived trait behavior (e.g., Default no longer valid if field lacks Default impl)
  Mitigation: Enforce compilation checks in CI; document trait requirements in type-level rustdoc comments
  Owner: engineering team

## Implementation Notes

- Apply #[derive(Clone, Debug)] to all domain types in lib.rs, diagnostic.rs, parser.rs, and matcher.rs that represent immutable test metadata
- Add #[derive(Default)] to parser state types (DirectiveMap, ParserState) that require zero-cost initialization
- Apply #[derive(serde::Deserialize)] to configuration types loaded from markdown directives (MdtestDirective, TestConfiguration)
- Document in rustdoc comments when manual trait implementations are preferred over derive macros (e.g., types with non-cloneable resources)
- Use cargo-expand or rust-analyzer to inspect generated code and verify derived implementations match expectations

## Continuation Context


Verify commands:
- grep -r '#\[derive(' crates/mdtest/src/*.rs | grep -E '(Clone|Debug|Default|Deserialize)' | wc -l
- cargo clippy --package mdtest -- -D clippy::missing_trait_methods
- cargo test --package mdtest --lib -- --nocapture 2>&1 | grep -i 'derive'

Accept when:
- All domain model types in crates/mdtest/src/*.rs derive at least Clone and Debug
- Parser state types derive Default and configuration types derive serde::Deserialize
- Clippy passes without warnings about missing trait implementations or inefficient clones
- Test suite execution completes without performance regressions in snapshot comparison or diagnostic filtering

## Enforcement

- Verified by: Automated CI checks using cargo clippy with deny warnings for missing derive macros
- Verified by: Code review checklist requiring derive macro justification for new domain types
- Verified by: Periodic grep audits of crates/mdtest/src/*.rs for derive macro consistency
- Violation handling: CI build fails if domain types lack required derive macros (Clone, Debug)
- Violation handling: Code review blocks merge if new domain types do not document derive macro choices
- Violation handling: Performance regression tests flag expensive clone operations in hot paths
- Exception process: Submit exception request documenting why manual trait implementation is required
- Exception process: Module maintainer reviews exception and approves if justified by performance, security, or correctness concerns
- Exception process: Document exception rationale in type-level rustdoc comments with reference to this ADR