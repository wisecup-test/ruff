# Standardize std::backtrace and std::fmt for Test Mocking Infrastructure: String Data Test

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate implements a markdown-based testing framework that requires consistent error reporting and diagnostic formatting across test execution, snapshot comparison, and diagnostic matching.
- Test infrastructure modules (lib.rs, parser.rs, matcher.rs) consistently import std::backtrace::BacktraceStatus, std::fmt::{Display, Write}, and std::borrow::Cow for error handling and formatting.
- The testing framework integrates with external libraries (colored::Colorize, camino::Utf8Path, ruff_db, ruff_python_ast) requiring standardized type conversions and display implementations.
- Diagnostic filtering, snapshot updates, and code block parsing require consistent range tracking using start() methods on Range types and token offsets.

## Problem Statement

Test mocking infrastructure across multiple modules requires consistent error representation, backtrace handling, and formatted output to ensure reliable diagnostic reporting, snapshot comparison, and test result presentation without fragmentation across different formatting approaches.

## Decision

1. MUST: String data in test contexts MUST use std::borrow::Cow to minimize allocations during snapshot comparison and diagnostic matching

## Policy Block

- MUST String data in test contexts MUST use std::borrow::Cow to minimize allocations during snapshot comparison and diagnostic matching

In scope:
- All modules within crates/mdtest/src/ (lib.rs, parser.rs, matcher.rs)
- Error types and diagnostic structures used in test execution
- Snapshot comparison and inline snapshot update logic
- Code block parsing and directive processing

Out of scope:
- External library integration code (ruff_db, ruff_python_ast) that defines its own formatting
- Test fixtures and example markdown files
- Build scripts and configuration files

## Rationale

- Evidence shows consistent import patterns across 3 files with 90.40% confidence, indicating deliberate architectural choice rather than coincidental usage
- std::backtrace::BacktraceStatus appears in both lib.rs and parser.rs, enabling consistent error context across test execution and parsing phases
- std::fmt::{Display, Write} and std::borrow::Cow usage patterns support zero-copy string handling during diagnostic filtering and snapshot comparison operations
- Integration with colored::Colorize and camino::Utf8Path requires standardized Display implementations for consistent terminal output

## Consequences

Positive:
- Consistent error representation across test execution, parsing, and matching phases improves debuggability
- Cow<str> usage reduces allocations during snapshot comparison and diagnostic filtering operations
- Standardized Display implementations enable seamless integration with colored terminal output
- Backtrace capture provides detailed error context for test failures and panic handling

Negative:
- std::backtrace requires nightly Rust or specific feature flags, potentially limiting compiler version flexibility
- Consistent Cow usage adds cognitive overhead for developers unfamiliar with zero-copy patterns
- Display trait implementations increase boilerplate for custom diagnostic types

## Alternatives

- Use anyhow or thiserror crates for error handling instead of manual std::fmt implementations (rejected)
  Rejected because: Evidence shows direct std::fmt usage across all three modules, indicating preference for minimal dependencies in test infrastructure
  When valid: For application code outside test infrastructure where ergonomic error handling is prioritized over dependency minimization
- Use String instead of Cow<str> for all string data (rejected)
  Rejected because: Snapshot comparison and diagnostic filtering require efficient string handling without unnecessary allocations
  When valid: For test modules where string data is always owned and allocation cost is negligible
- Implement custom backtrace capture mechanism (rejected)
  Rejected because: std::backtrace::BacktraceStatus provides standardized interface consistent with Rust ecosystem conventions
  When valid: For platforms where std::backtrace is unavailable or when custom stack unwinding is required

## Risks

- std::backtrace API stability may change as it transitions from nightly to stable
  Mitigation: Monitor Rust RFC process and prepare migration path if BacktraceStatus API changes
  Owner: mdtest maintainers
- Manual Display implementations may diverge across modules leading to inconsistent output formatting
  Mitigation: Implement shared formatting utilities and enforce consistency through code review and integration tests
  Owner: engineering team
- Cow usage patterns may be misapplied leading to unnecessary clones or lifetime complexity
  Mitigation: Document Cow usage guidelines and provide examples in test infrastructure documentation
  Owner: engineering team

## Implementation Notes

- Import std::backtrace::BacktraceStatus at module level in all test infrastructure files
- Implement Display trait for custom diagnostic types using std::fmt::Write for buffer operations
- Use Cow::Borrowed for string slices from parsed source and Cow::Owned only when transformation is required
- Apply colored::Colorize methods consistently: .red() for errors, .yellow() for warnings, .green() for success
- Use .start() method for Range types when calculating offsets for diagnostic positioning and code block boundaries

## Continuation Context


Verify commands:
- grep -r 'use std::backtrace::BacktraceStatus' crates/mdtest/src/
- grep -r 'use std::fmt::{Display' crates/mdtest/src/
- grep -r 'use std::borrow::Cow' crates/mdtest/src/
- cargo test --package mdtest -- --nocapture 2>&1 | grep -E '(error|warning|success)' | head -20

Accept when:
- All three core test modules (lib.rs, parser.rs, matcher.rs) import std::backtrace::BacktraceStatus
- Custom diagnostic types implement std::fmt::Display with consistent formatting
- String data in snapshot comparison uses Cow<str> to avoid unnecessary allocations
- Test output includes colored terminal formatting using colored::Colorize

## Enforcement

- Verified by: Automated grep checks in CI pipeline for required imports
- Verified by: Cargo clippy lints for Display trait implementations
- Verified by: Integration tests validating consistent error output formatting
- Verified by: Code review checklist for new test infrastructure modules
- Violation handling: CI build fails if required std imports are missing from test infrastructure modules
- Violation handling: Code review blocks merge if Display implementations are inconsistent
- Violation handling: Clippy warnings escalated to errors for missing trait implementations
- Exception process: Document exception rationale in module-level comments
- Exception process: Obtain approval from mdtest maintainers for deviations from standard imports
- Exception process: Add suppression annotations with expiration date for temporary exceptions