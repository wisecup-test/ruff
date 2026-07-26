# Standardize std::backtrace and Range-Based Input Validation in Tracing Contexts: Modules That Extract

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is active for all code within the mdtest crate that performs diagnostic reporting, error handling, or trace point extraction from source ranges.

## Context

- The mdtest crate processes markdown test files and generates diagnostics with precise source location tracking, requiring consistent range extraction from TextRange and diagnostic structures
- Error reporting and diagnostic formatting depend on std::backtrace::BacktraceStatus for debugging context and std::fmt traits (Display, Write) for structured output
- Multiple modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) independently implement range.start() extraction patterns for tracing token positions and diagnostic offsets
- The codebase integrates third-party libraries (ruff_db, ruff_source_file, ruff_text_size, colored) that expose range-based APIs requiring validation before use
- Environment variable access (MDTEST_TEST_FILTER, MDTEST_GITHUB_ANNOTATIONS_FORMAT) and cache layer operations (get() calls) introduce external input vectors that must be validated before processing

## Problem Statement

Without standardized input validation and range boundary checking in tracing contexts, the mdtest crate risks panics from out-of-bounds range access, inconsistent error reporting when backtrace capture fails, and diagnostic misalignment when token ranges exceed source file boundaries. The pattern of using std::backtrace and range.start() extraction appears across four files but lacks unified validation rules, creating maintenance burden and potential runtime failures.

## Decision

1. MUST: All modules that extract trace points via range.start() or range.end() MUST validate that the range is within the bounds of the source text before dereferencing

## Policy Block

- MUST All modules that extract trace points via range.start() or range.end() MUST validate that the range is within the bounds of the source text before dereferencing

In scope:
- All modules within crates/mdtest/src/ that perform diagnostic reporting
- Functions that extract range.start() or range.end() from TextRange, diagnostic_range, or backtick_offsets
- Error handling code that captures or formats std::backtrace::Backtrace
- Cache layer access patterns using get() on test_file.code_blocks, section.directives, or suite.files
- Environment variable reads for MDTEST_TEST_FILTER and MDTEST_GITHUB_ANNOTATIONS_FORMAT

Out of scope:
- Third-party library internals (ruff_db, ruff_source_file, ruff_text_size, colored) that provide their own validation
- Test code that intentionally triggers boundary conditions for validation testing
- Serialization/deserialization code using serde::Deserialize where validation is deferred to schema enforcement

Exceptions:
- EXC-001: Performance-critical hot paths where range bounds have been proven valid by prior type-level guarantees (e.g., OneIndexed types from ruff_source_file)

## Rationale

- The pattern appears consistently across 4 files (lib.rs, diagnostic.rs, parser.rs, matcher.rs) with 90.48% confidence, indicating an established architectural practice that requires formalization
- Range-based tracing operations (range.start(), token_range()) are fundamental to diagnostic accuracy but introduce panic risk if bounds are not validated
- std::backtrace::BacktraceStatus handling is critical for debugging production issues, and inconsistent handling degrades observability
- The security.input_validation facet detection indicates that external inputs (environment variables, cache lookups) are present and require defensive validation

## Consequences

Positive:
- Eliminates panic risk from out-of-bounds range access in diagnostic reporting and tracing operations
- Improves debuggability by ensuring backtrace capture failures are handled gracefully with fallback error messages
- Standardizes validation patterns across the mdtest crate, reducing cognitive load for maintainers
- Enhances security posture by validating external inputs (environment variables, cache data) before use

Negative:
- Adds validation overhead to hot paths in diagnostic formatting and token range extraction
- Increases code verbosity with explicit bounds checking and Result handling
- May require refactoring existing code that assumes valid ranges without explicit checks
- Introduces potential for false positives if validation is overly strict for edge cases

## Alternatives

- Use unchecked range access with debug_assert! for bounds validation only in debug builds (rejected)
  Rejected because: Diagnostic misalignment and panics in production would degrade user experience and observability, and the performance cost of validation is acceptable for non-hot-path tracing operations
  When valid: Only in proven hot paths where profiling demonstrates unacceptable overhead and type-level guarantees exist
- Introduce a validated Range wrapper type that enforces bounds checking at construction time (deferred)
  Rejected because: Requires significant refactoring to integrate with existing ruff_text_size::TextRange and std::ops::Range usage, but may be valuable for future type safety improvements
  When valid: If range validation bugs become a recurring issue or if the codebase adopts a stronger type-driven validation strategy
- Rely on upstream library validation in ruff_db and ruff_source_file without additional checks (rejected)
  Rejected because: Evidence shows mdtest performs its own range extraction and cache lookups that are not covered by upstream validation, creating gaps in defensive programming
  When valid: Never for mdtest-specific operations; only for direct pass-through of upstream types

## Risks

- Performance degradation in diagnostic-heavy workloads due to repeated bounds checking on every range.start() call
  Mitigation: Profile hot paths and apply exception EXC-001 for proven performance-critical code with type-level safety guarantees
  Owner: mdtest maintainers
- Incomplete migration leaving some range access patterns unvalidated, creating inconsistent safety guarantees
  Mitigation: Use grep-based verification commands to audit all range.start() and range.end() calls for validation patterns
  Owner: engineering team
- Overly strict validation rejecting valid edge cases (e.g., empty ranges, zero-width diagnostics) and breaking legitimate use cases
  Mitigation: Define clear validation semantics for edge cases in implementation notes and add regression tests for boundary conditions
  Owner: engineering team

## Implementation Notes

- Create a validation helper function validate_range(range: TextRange, source_len: usize) -> Result<TextRange, ValidationError> for reuse across modules
- For std::backtrace::BacktraceStatus, use match expressions to handle Captured, Disabled, and Unsupported variants explicitly with fallback messages
- Wrap cache layer get() calls with ok_or_else() or unwrap_or_default() patterns that provide context-specific error messages
- For environment variable access, use std::env::var().unwrap_or_else(|_| default_value) with logged warnings for missing variables
- Document the validation contract in module-level comments for lib.rs, diagnostic.rs, parser.rs, and matcher.rs

## Continuation Context


Verify commands:
- grep -rn 'range\.start()\|range\.end()' crates/mdtest/src/ | grep -v 'validate\|check\|is_valid' | wc -l | test $(cat) -eq 0
- grep -rn 'BacktraceStatus' crates/mdtest/src/ | xargs grep -L 'match.*BacktraceStatus\|if.*status' | wc -l | test $(cat) -eq 0
- grep -rn '\.get(' crates/mdtest/src/ | grep -v 'ok_or\|unwrap_or\|match\|if let' | wc -l | test $(cat) -lt 5

Accept when:
- All range.start() and range.end() calls in crates/mdtest/src/ are preceded by bounds validation or wrapped in safe accessor functions
- All BacktraceStatus usage includes explicit handling for Captured, Disabled, and Unsupported states without panicking
- Cache layer get() calls use Result/Option combinators (ok_or, unwrap_or, if let, match) rather than bare unwrap() or expect()

## Enforcement

- Verified by: CI pipeline runs grep-based verification commands to detect unvalidated range access patterns
- Verified by: Code review checklist includes validation of range bounds and backtrace handling in diagnostic code
- Verified by: Clippy lints configured to warn on unwrap() and expect() usage in modules performing range extraction
- Violation handling: CI build fails if verification commands detect unvalidated range access patterns above threshold
- Violation handling: Code review blocks merge if new diagnostic code lacks explicit validation for range bounds or backtrace states
- Violation handling: Runtime panics from range access trigger incident review to add missing validation
- Exception process: Submit exception request (EXC-001) with performance profiling data showing unacceptable overhead
- Exception process: Provide proof of type-level safety guarantees (e.g., OneIndexed types) that eliminate need for runtime validation
- Exception process: Obtain approval from two maintainers and document the safety rationale in inline comments