# Adopt Rust Standard Library Types for Input Validation and Type Safety: Text Range Operations

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate processes markdown test files containing Python code blocks that require parsing, validation, and diagnostic reporting across multiple file types
- Input validation requirements span multiple domains: backtrace handling (std::backtrace::BacktraceStatus), text range operations (std::ops::Range, std::ops::Deref), formatting operations (std::fmt::Display, std::fmt::Write), and path validation (camino::Utf8Path)
- The codebase handles untrusted input from markdown files, environment variables (MDTEST_TEST_FILTER, MDTEST_GITHUB_ANNOTATIONS_FORMAT), and diagnostic data that must be validated before processing
- Type-safe abstractions from std::borrow::Cow, std::cmp::Ordering, and std::sync::LazyLock are used to ensure memory safety and prevent common validation errors during test execution

## Problem Statement

The mdtest testing framework must validate and process diverse input types from markdown files, environment variables, and diagnostic data while maintaining type safety and preventing common input validation vulnerabilities such as buffer overflows, invalid UTF-8 sequences, and unchecked range operations.

## Decision

1. MUST: All text range operations MUST use std::ops::Range and std::ops::Deref to ensure bounds checking and prevent out-of-bounds access

## Policy Block

- MUST All text range operations MUST use std::ops::Range and std::ops::Deref to ensure bounds checking and prevent out-of-bounds access

In scope:
- All modules in the mdtest crate: lib.rs, diagnostic.rs, parser.rs, matcher.rs
- Input validation for markdown file parsing and code block extraction
- Environment variable validation for test filtering and output formatting
- Diagnostic data validation including text ranges, line indices, and file paths
- Type-safe operations on untrusted input from external sources

Out of scope:
- Third-party library implementations (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia)
- Serialization/deserialization logic handled by serde::Deserialize
- Terminal output formatting handled by colored::Colorize
- Python source type detection handled by ruff_python_ast::PySourceType

## Rationale

- Evidence shows consistent use of Rust standard library types across 4 files (lib.rs, diagnostic.rs, parser.rs, matcher.rs) with 90.48% confidence, indicating a deliberate architectural choice
- The pattern combines multiple std types (backtrace, ops, fmt, borrow, cmp, sync) to create defense-in-depth for input validation, preventing entire classes of vulnerabilities through type system guarantees
- Using camino::Utf8Path instead of std::path::Path enforces UTF-8 validity at the type level, eliminating a common source of validation errors in cross-platform file handling
- The integration with ruff_db types (Diagnostic, OneIndexed, TextRange) demonstrates that std types provide the foundation for higher-level domain-specific validation abstractions

## Consequences

Positive:
- Type system enforces input validation at compile time, eliminating entire classes of runtime validation errors
- Memory safety guarantees from Rust std types prevent buffer overflows, use-after-free, and data races in input processing
- Consistent validation patterns across modules improve code maintainability and reduce cognitive load for developers
- Zero-cost abstractions ensure validation overhead is minimal or eliminated through compiler optimization

Negative:
- Learning curve for developers unfamiliar with Rust's ownership model and std type semantics
- Type system constraints may require additional boilerplate for complex validation scenarios involving multiple input sources
- Interoperability with C/C++ libraries or FFI boundaries requires explicit conversion and validation logic
- Error messages from type system violations can be verbose and difficult to interpret for validation failures

## Alternatives

- Use raw pointer arithmetic and manual bounds checking for input validation (rejected)
  Rejected because: Manual validation is error-prone and eliminates Rust's compile-time safety guarantees, increasing vulnerability surface area
  When valid: Never valid in safe Rust code; only acceptable in unsafe blocks with documented safety invariants
- Rely on third-party validation libraries (e.g., validator crate) for all input validation (rejected)
  Rejected because: Adds unnecessary dependencies when std types provide sufficient type-level validation; increases attack surface and maintenance burden
  When valid: Valid for complex domain-specific validation rules not expressible through type system (e.g., email format, credit card validation)
- Use String and usize primitives with runtime validation checks (rejected)
  Rejected because: Runtime validation can be bypassed or forgotten; std types like Utf8Path and Range provide stronger compile-time guarantees
  When valid: Valid only when validation logic is too complex to express in type system and must be deferred to runtime

## Risks

- Developers may use unsafe blocks to bypass type system validation, undermining security guarantees
  Mitigation: Enforce code review requirements for all unsafe blocks; use automated linting to flag unsafe usage; document safety invariants explicitly
  Owner: Engineering team
- Type system complexity may lead to incorrect use of std types, creating subtle validation bugs
  Mitigation: Provide comprehensive documentation and examples; implement integration tests covering edge cases; use property-based testing for validation logic
  Owner: Engineering team
- Future Rust std library changes may deprecate or modify validation type semantics
  Mitigation: Pin Rust toolchain version in CI; monitor Rust RFC process for breaking changes; maintain compatibility layer for std type migrations
  Owner: Engineering team

## Implementation Notes

- Use camino::Utf8Path instead of std::path::Path for all file path operations to enforce UTF-8 validity
- Wrap all text range operations in std::ops::Range to leverage automatic bounds checking
- Implement Display and Write traits using std::fmt for all custom types that require string formatting
- Use std::borrow::Cow for string data that may be borrowed or owned to optimize allocation patterns
- Validate environment variables immediately after std::env::var calls with explicit error handling
- Leverage std::sync::LazyLock for static validation data that requires thread-safe initialization

## Continuation Context


Verify commands:
- grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l
- grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l
- grep -r 'use std::fmt::{.*Display.*Write' crates/mdtest/src/ | wc -l
- grep -r 'std::env::var' crates/mdtest/src/ | grep -v '.unwrap()' | wc -l

Accept when:
- All four core modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import and use std::ops::Range for text range operations
- All file path operations use camino::Utf8Path instead of std::path::Path
- All environment variable accesses use std::env::var with explicit error handling (no unwrap calls)
- All custom types implement std::fmt::Display for string formatting

## Enforcement

- Verified by: Automated CI checks using grep patterns to verify std type usage in security-sensitive code paths
- Verified by: Clippy lints configured to warn on unsafe blocks and raw pointer usage in validation logic
- Verified by: Code review checklist requiring verification of std type usage for all input validation changes
- Verified by: Integration tests validating bounds checking and UTF-8 validation behavior
- Violation handling: CI pipeline fails if grep verification commands detect missing std type usage in new code
- Violation handling: Code review blocks merge if validation logic bypasses type system guarantees
- Violation handling: Security review required for any unsafe blocks introduced in input validation paths
- Violation handling: Automated issue creation for violations detected in existing code with priority based on severity
- Exception process: Document technical justification for exception including performance measurements or FFI requirements
- Exception process: Security team review and approval required for exceptions in input validation paths
- Exception process: Exceptions must include compensating controls (e.g., additional runtime checks, fuzzing coverage)
- Exception process: Exception documentation added to module-level comments with expiration date for review