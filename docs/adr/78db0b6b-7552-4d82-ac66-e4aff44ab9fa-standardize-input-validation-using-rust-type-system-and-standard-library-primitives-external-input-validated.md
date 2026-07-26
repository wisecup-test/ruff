# Standardize Input Validation Using Rust Type System and Standard Library Primitives: External Input Validated

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase processes external markdown test files containing code blocks, diagnostics, and directives that require parsing and validation before execution
- Input sources include file paths (camino::Utf8Path), text ranges (ruff_text_size::TextRange), environment variables (std::env::var), and structured data from external files
- The mdtest crate handles untrusted input through multiple layers: parser.rs for markdown parsing, diagnostic.rs for diagnostic validation, matcher.rs for pattern matching, and lib.rs for orchestration
- Type-safe validation patterns using Rust's std library (Cow, Range, OneIndexed) and domain-specific types (PySourceType, TextRange, Diagnostic) are consistently applied across all input processing paths

## Problem Statement

External input from markdown files, environment variables, and file system paths must be validated and sanitized before processing to prevent injection attacks, path traversal vulnerabilities, and runtime panics from malformed data. Without systematic input validation using type-safe primitives, the test harness could execute arbitrary code, access unauthorized files, or crash when processing untrusted test specifications.

## Decision

1. MUST: All external input MUST be validated using Rust's type system primitives (std::borrow::Cow, std::ops::Range, std::ops::Deref) before processing

## Policy Block

- MUST All external input MUST be validated using Rust's type system primitives (std::borrow::Cow, std::ops::Range, std::ops::Deref) before processing

In scope:
- All markdown test file parsing in mdtest crate
- Environment variable access (MDTEST_TEST_FILTER, MDTEST_GITHUB_ANNOTATIONS_FORMAT)
- File path resolution and validation
- Diagnostic range and offset calculations
- Code block extraction and backtick offset parsing
- Directive parsing from markdown sections

Out of scope:
- Internal data structures already validated at module boundaries
- Hardcoded constants and literals in source code
- Data generated programmatically within trusted modules
- Test fixtures with known-good data

Exceptions:
- EXC-001: Performance-critical paths where input has been pre-validated by upstream type system guarantees

## Rationale

- Evidence shows consistent use of type-safe primitives (Cow, Range, Utf8Path, OneIndexed, TextRange) across 4 files with 90.48% confidence, indicating an established validation pattern
- The mdtest crate processes untrusted markdown files containing executable code blocks, making input validation critical for preventing code injection and path traversal attacks
- Rust's type system provides zero-cost abstractions for validation, allowing compile-time guarantees without runtime overhead compared to manual string validation
- Centralized validation at module boundaries (parser.rs, diagnostic.rs, matcher.rs) creates clear security perimeters and simplifies audit surface

## Consequences

Positive:
- Compile-time prevention of common input validation bugs (buffer overflows, invalid UTF-8, out-of-bounds access)
- Type-safe APIs prevent accidental bypass of validation logic by making invalid states unrepresentable
- Clear audit trail through type signatures showing which data has been validated
- Zero runtime overhead for validation using Rust's zero-cost abstractions

Negative:
- Increased cognitive load for developers unfamiliar with domain-specific types (OneIndexed, TextRange, PySourceType)
- Additional dependencies on validation libraries (camino, ruff_text_size, ruff_source_file) increase compilation time
- Type conversions at boundaries may introduce boilerplate code
- Stricter validation may reject edge cases that would have been handled gracefully with looser validation

## Alternatives

- Manual string validation using regex and bounds checking at point of use (rejected)
  Rejected because: Manual validation is error-prone, lacks compile-time guarantees, and creates scattered validation logic that is difficult to audit
  When valid: Prototyping or one-off scripts where type safety overhead exceeds risk
- Runtime validation framework with dynamic checks and sanitization (rejected)
  Rejected because: Runtime validation incurs performance overhead and cannot provide compile-time guarantees that prevent bugs before deployment
  When valid: Dynamic languages or scenarios where input schema is unknown at compile time
- Hybrid approach using type system for structure and runtime checks for business logic (accepted)
  When valid: Current approach combines type-safe primitives for structural validation with runtime checks (get(), filter()) for business logic

## Risks

- Type system validation may be bypassed using unsafe code or unchecked conversions
  Mitigation: Enforce code review for all unsafe blocks and use clippy lints to detect unchecked conversions
  Owner: Security team + code reviewers
- Third-party validation libraries (camino, ruff_text_size) may contain vulnerabilities
  Mitigation: Regular dependency audits using cargo-audit and pin critical dependencies with security review
  Owner: Engineering team
- Overly strict validation may reject legitimate edge cases, causing false positives in test execution
  Mitigation: Comprehensive test suite covering edge cases and clear error messages guiding users to fix invalid input
  Owner: Engineering team

## Implementation Notes

- Use camino::Utf8Path for all file path handling instead of std::path::Path to enforce UTF-8 validity
- Wrap all text offsets in ruff_source_file::OneIndexed and ranges in ruff_text_size::TextRange to prevent off-by-one errors
- Access environment variables using std::env::var with explicit .unwrap_or_default() or .ok() to handle missing values
- Implement serde::Deserialize for configuration structures to validate structured input at deserialization time
- Use std::borrow::Cow for input that may be borrowed or owned, avoiding unnecessary allocations while maintaining safety
- Log validation failures using tracing::error! with context about the invalid input for debugging

## Continuation Context


Verify commands:
- grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l
- grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l
- grep -r 'use std::borrow::Cow' crates/mdtest/src/ | wc -l
- grep -r 'std::env::var' crates/mdtest/src/ | grep -v 'unwrap()' | wc -l
- cargo clippy -- -D clippy::indexing_slicing -D clippy::unwrap_used

Accept when:
- All file path operations use camino::Utf8Path types
- All text range operations use ruff_text_size::TextRange or ruff_source_file::OneIndexed types
- All environment variable access includes explicit error handling (no bare .unwrap())
- Clippy passes with indexing_slicing and unwrap_used lints enabled
- No raw string slicing without prior bounds validation via Range types

## Enforcement

- Verified by: Clippy lints in CI pipeline (clippy::indexing_slicing, clippy::unwrap_used)
- Verified by: Code review checklist requiring type-safe validation for all external input
- Verified by: Automated grep checks in CI verifying presence of validation types (Utf8Path, TextRange, Cow)
- Violation handling: CI pipeline fails on clippy violations related to unsafe indexing or unwrapping
- Violation handling: Code review blocks merge if external input lacks type-safe validation
- Violation handling: Security team notified for violations in security-critical paths (file access, code execution)
- Exception process: Submit exception request with performance benchmarks or technical justification
- Exception process: Security team review for security-critical paths
- Exception process: Document exception rationale in code comments with EXC-001 reference
- Exception process: Re-evaluate exceptions quarterly during security review