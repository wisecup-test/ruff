# Enforce std Library Input Validation for Internal API Boundaries: Internal Functions Accepting

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate processes external markdown files containing Python code blocks that require parsing, validation, and execution, creating multiple trust boundaries between user-provided content and internal processing logic
- Input validation is implemented using standard library types (std::borrow::Cow, std::ops::Range, std::fmt) rather than specialized validation frameworks, establishing a pattern of zero-dependency validation at API boundaries
- Three core modules (lib.rs, parser.rs, matcher.rs) consistently apply std-based validation patterns when handling external data sources including file paths (camino::Utf8Path), environment variables (std::env::var), and diagnostic ranges
- The codebase demonstrates defensive programming through backtrace capture (std::backtrace::BacktraceStatus) and error formatting (std::fmt::{Display, Write}) at validation failure points, indicating a pattern of detailed error context preservation

## Problem Statement

Internal APIs in the mdtest crate must validate untrusted input from markdown files, environment variables, and external file paths without introducing heavy validation framework dependencies, while maintaining clear error reporting and diagnostic capabilities across module boundaries.

## Decision

1. MUST: All internal API functions accepting external input (file paths, environment variables, user content) MUST validate input using std library types (Cow, Range, Result) before processing

## Policy Block

- MUST All internal API functions accepting external input (file paths, environment variables, user content) MUST validate input using std library types (Cow, Range, Result) before processing

In scope:
- All functions in mdtest crate modules (lib.rs, parser.rs, matcher.rs) that accept external input
- Environment variable access via std::env::var (MDTEST_TEST_FILTER, MDTEST_GITHUB_ANNOTATIONS_FORMAT)
- File path handling through camino::Utf8Path
- Diagnostic range processing and token offset calculations
- Code block parsing and snapshot matching operations

Out of scope:
- Third-party crate APIs (ruff_db, ruff_python_ast, ruff_source_file) which have their own validation contracts
- Internal pure functions operating only on already-validated data structures
- Test-only code paths where input is statically known

Exceptions:
- EXC-001: Performance-critical hot paths where input has been pre-validated by a trusted caller within the same module

## Rationale

- The pattern appears consistently across 3 files with 90.40% confidence, indicating an established architectural practice rather than isolated implementation choices
- Using std library types for validation eliminates external validation framework dependencies, reducing supply chain risk and compilation overhead for a testing utility crate
- Backtrace capture at validation boundaries provides essential debugging context for test failures involving complex markdown parsing and Python code execution
- Type-level enforcement via camino::Utf8Path prevents an entire class of path encoding bugs at compile time rather than runtime

## Consequences

Positive:
- Zero additional dependencies for input validation reduces attack surface and improves build times
- Consistent use of std types creates a uniform validation interface across internal module boundaries
- Backtrace preservation enables rapid diagnosis of validation failures in complex test scenarios
- Type-level path validation (Utf8Path) catches encoding issues at compile time rather than runtime

Negative:
- Manual validation using std types requires more boilerplate compared to specialized validation frameworks
- Lack of centralized validation logic may lead to inconsistent validation patterns across modules if not carefully reviewed
- Backtrace capture adds runtime overhead to validation failure paths, though this is acceptable for a testing tool

## Alternatives

- Adopt a validation framework like validator or garde for structured validation rules (rejected)
  Rejected because: Adds external dependencies to a testing utility crate where std types provide sufficient validation capabilities; framework overhead not justified by validation complexity
  When valid: If validation requirements grow to include complex cross-field validation, regex patterns, or custom validation rules that become unwieldy with std types
- Implement custom validation traits and macros to reduce boilerplate (rejected)
  Rejected because: Increases codebase complexity and maintenance burden; std types are universally understood by Rust developers without learning custom abstractions
  When valid: If validation patterns become highly repetitive across 10+ modules and code review identifies significant duplication
- Defer validation to external crates (ruff_db, ruff_python_ast) and trust their input handling (rejected)
  Rejected because: Creates implicit trust boundaries without explicit validation contracts; external crates may change validation behavior in updates
  When valid: Never for untrusted external input; only for internal data structures already validated by trusted components

## Risks

- Inconsistent validation patterns may emerge across modules as new contributors add code without following established std-based validation conventions
  Mitigation: Add validation pattern examples to CONTRIBUTING.md; implement clippy lints or custom lints to detect missing validation at API boundaries; require code review from module owners for new internal APIs
  Owner: mdtest crate maintainers
- Backtrace capture overhead may impact performance in high-frequency validation scenarios if validation is called in tight loops
  Mitigation: Profile validation hot paths; consider lazy backtrace capture only when validation fails; document performance characteristics in API documentation
  Owner: engineering team
- Type-level validation via Utf8Path may be bypassed if developers use std::path::Path or String types and convert at the last moment
  Mitigation: Enforce Utf8Path usage through API design (accept only Utf8Path parameters); add clippy::disallowed_types configuration to warn on Path usage in validation contexts
  Owner: engineering team

## Implementation Notes

- Use std::borrow::Cow<'_, str> for string inputs to avoid allocations when validation passes without modification; clone only when normalization or sanitization is required
- Capture backtraces using std::backtrace::Backtrace::capture() in error types; check BacktraceStatus to determine if backtrace is available before formatting
- Validate range boundaries explicitly by calling .start() and .end() methods and checking against valid bounds before indexing or slicing operations
- Implement std::fmt::Display for all validation error types to ensure consistent error formatting; use write! macro to compose error messages with context

## Continuation Context


Verify commands:
- grep -r 'pub fn.*Utf8Path' crates/mdtest/src/ | grep -v 'test' | wc -l
- grep -r 'std::backtrace::BacktraceStatus' crates/mdtest/src/ | wc -l
- grep -r 'std::borrow::Cow' crates/mdtest/src/ | wc -l
- cargo clippy --package mdtest -- -D clippy::unwrap_used -D clippy::expect_used

Accept when:
- All public API functions accepting external input use Utf8Path, Cow, or Range types with explicit validation
- Backtrace capture is present in error types for validation failures (grep finds BacktraceStatus usage)
- Clippy passes with unwrap_used and expect_used denied, forcing Result-based error handling

## Enforcement

- Verified by: Code review checklist requiring validation pattern verification for new internal APIs
- Verified by: Clippy lints (clippy::unwrap_used, clippy::expect_used) enforced in CI pipeline
- Verified by: Grep-based verification in CI checking for Utf8Path and backtrace usage patterns
- Violation handling: CI build fails if clippy lints detect unwrap/expect usage in validation code paths
- Violation handling: Code review blocks merge if new internal APIs lack std-based validation for external input
- Violation handling: Post-merge violations trigger refactoring tickets assigned to the committing developer
- Exception process: Developer documents validation contract in function documentation explaining why std validation is not applicable
- Exception process: Module owner reviews and approves exception in code review with explicit comment
- Exception process: Exception is recorded in module-level documentation with rationale and alternative validation approach