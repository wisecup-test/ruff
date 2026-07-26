# Adopt std Input Validation Pattern in Testing Infrastructure: Text Range Inputs

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Context

- The mdtest testing infrastructure processes markdown files containing code blocks with embedded diagnostics, requiring robust parsing and validation of text ranges, backtrace data, and diagnostic messages
- Test execution involves parsing user-provided markdown with Python code snippets, where malformed input could cause panics, incorrect test results, or security vulnerabilities
- The codebase uses Rust's std library types (backtrace::BacktraceStatus, fmt::Display, fmt::Write, ops::Deref, ops::Range, borrow::Cow, cmp::Ordering, sync::LazyLock) to validate and sanitize inputs before processing
- External dependencies (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia, camino, colored, serde) provide additional validation primitives for file paths, text ranges, and diagnostic data
- Environment variables (MDTEST_TEST_FILTER, MDTEST_GITHUB_ANNOTATIONS_FORMAT) are read from untrusted sources and require validation before use

## Problem Statement

Testing infrastructure that processes user-provided markdown files and embedded code blocks must validate all inputs to prevent panics, incorrect test results, and potential security issues. Without systematic input validation using std library primitives and type-safe wrappers, the testing framework is vulnerable to malformed ranges, invalid UTF-8, out-of-bounds access, and injection attacks through environment variables or markdown content.

## Decision

1. MUST: All text range inputs (TextRange, Range<usize>) MUST be validated using std::ops::Range and bounds-checked against source file length before dereferencing

## Policy Block

- MUST All text range inputs (TextRange, Range<usize>) MUST be validated using std::ops::Range and bounds-checked against source file length before dereferencing

In scope:
- All markdown parsing code in crates/mdtest/src/parser.rs
- All diagnostic processing code in crates/mdtest/src/diagnostic.rs
- All pattern matching code in crates/mdtest/src/matcher.rs
- All test execution code in crates/mdtest/src/lib.rs
- Environment variable reads for test configuration
- File path operations on test files and snapshots

Out of scope:
- Internal ruff_db validation logic (handled by dependency)
- Colored output formatting (cosmetic, non-security-critical)
- Serde deserialization validation (handled by serde framework)

Exceptions:
- EXC-001: Performance-critical hot paths where inputs are pre-validated by upstream callers

## Rationale

- Evidence shows consistent use of std validation primitives across 4 files (lib.rs, diagnostic.rs, parser.rs, matcher.rs) with 90.48% confidence, indicating an established pattern
- The testing infrastructure processes untrusted markdown input and environment variables, making input validation critical for security and correctness
- Rust's std library provides zero-cost abstractions (Range, Cow, Ordering) that enforce validation at compile-time through the type system
- Integration with ruff_* libraries requires validated inputs (TextRange, OneIndexed, Utf8Path) that align with std validation patterns

## Consequences

Positive:
- Prevents panics from out-of-bounds access, invalid UTF-8, and malformed ranges during test execution
- Provides compile-time guarantees through Rust's type system, catching validation errors before runtime
- Enables safe processing of untrusted markdown files without manual bounds checking at every use site
- Maintains zero-cost abstraction principle with no runtime overhead for validated types

Negative:
- Increases verbosity at API boundaries where validation must occur, requiring explicit Result handling
- May introduce performance overhead in hot paths if validation is repeated unnecessarily
- Requires developers to understand Rust's ownership and borrowing model to use Cow and Range effectively
- Creates dependency on std library version compatibility for BacktraceStatus and LazyLock features

## Alternatives

- Use unchecked indexing with manual bounds checks at call sites (rejected)
  Rejected because: Manual validation is error-prone and provides no compile-time guarantees, increasing risk of panics and security vulnerabilities
  When valid: Never recommended for production code processing untrusted input
- Implement custom validation wrapper types instead of using std primitives (rejected)
  Rejected because: Reinventing std library validation duplicates effort and loses interoperability with ecosystem crates like ruff_* and camino
  When valid: Only when std primitives lack required functionality and no ecosystem crate provides it
- Defer all validation to external dependencies (ruff_db, camino) without std layer (rejected)
  Rejected because: Creates tight coupling to external APIs and loses control over validation semantics at module boundaries
  When valid: Acceptable for internal implementation details not exposed at public API boundaries

## Risks

- Performance degradation if validation is performed redundantly in nested function calls
  Mitigation: Use validated newtypes that carry proof of validation in their type, allowing inner functions to skip re-validation
  Owner: engineering team
- Incomplete validation coverage if developers bypass std primitives for convenience
  Mitigation: Enforce validation patterns through code review and add clippy lints to detect unchecked indexing
  Owner: engineering team
- Breaking changes in std library APIs (BacktraceStatus, LazyLock) across Rust versions
  Mitigation: Pin minimum Rust version in Cargo.toml and test against multiple Rust versions in CI
  Owner: engineering team

## Implementation Notes

- Wrap all text range operations in functions that return Result<Range<usize>, ValidationError> and validate against source length
- Use camino::Utf8Path::new() for all file path construction and validate existence before opening files
- Create a validated environment variable reader function that returns Result and validates format/content
- Add debug_assert! checks in performance-critical paths to verify validation contracts during development
- Document validation contracts in function signatures using doc comments and consider using newtype wrappers for validated data

## Continuation Context


Verify commands:
- grep -r 'std::env::var' crates/mdtest/src/ | grep -v 'Result' | wc -l | grep '^0$'
- grep -r '\.get(' crates/mdtest/src/ | grep -v 'unwrap_or\|ok_or\|?' | wc -l
- cargo clippy --all-targets -- -D clippy::indexing_slicing -D clippy::unwrap_used

Accept when:
- All environment variable reads are wrapped in Result handling with validation
- All slice/collection indexing uses checked methods (.get()) or validated Range types
- Clippy passes with indexing_slicing and unwrap_used lints enabled

## Enforcement

- Verified by: Clippy lints in CI pipeline (clippy::indexing_slicing, clippy::unwrap_used)
- Verified by: Code review checklist requiring validation for all external inputs
- Verified by: Unit tests with malformed inputs to verify panic-free error handling
- Violation handling: CI build fails if clippy lints detect unchecked indexing or unwrapping
- Violation handling: Code review blocks merge if validation is missing for external inputs
- Violation handling: Post-merge violations trigger immediate remediation ticket
- Exception process: Developer documents upstream validation contract in function documentation
- Exception process: Add debug_assert! checks to verify validation contract in debug builds
- Exception process: Obtain approval from two reviewers with rationale in PR description