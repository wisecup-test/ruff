# Enforce Input Validation Using Rust Standard Library Types in Public API Surfaces: Public Functions That

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate exposes public API surfaces (lib.rs, diagnostic.rs, parser.rs, matcher.rs) that process external input from markdown test files, code blocks, and diagnostic data
- Input validation requirements emerge from parsing untrusted markdown content, handling file paths, processing text ranges, and managing diagnostic output that may contain arbitrary user-provided data
- The codebase uses Rust standard library types (std::ops::Range, std::borrow::Cow, std::fmt types) alongside domain-specific libraries (ruff_db, ruff_source_file, ruff_text_size, camino, colored) to establish type-safe boundaries
- Environment variable access (MDTEST_TEST_FILTER, MDTEST_GITHUB_ANNOTATIONS_FORMAT) and file system operations require validation to prevent injection attacks and path traversal vulnerabilities
- The pattern appears consistently across 4 files with 90.48% confidence, indicating an established architectural approach rather than isolated implementation

## Problem Statement

Public API surfaces in the mdtest crate must safely process untrusted external input from markdown files, code blocks, file paths, and environment variables while maintaining type safety and preventing common security vulnerabilities such as injection attacks, path traversal, and buffer overflows. Without consistent input validation patterns, each module would implement ad-hoc validation logic, leading to inconsistent security posture and increased attack surface.

## Decision

1. MUST: All public API functions that accept external input MUST use Rust standard library types (std::ops::Range, std::borrow::Cow, std::fmt types) or validated domain types (camino::Utf8Path, ruff_text_size::TextRange) to enforce type-level constraints

## Policy Block

- MUST All public API functions that accept external input MUST use Rust standard library types (std::ops::Range, std::borrow::Cow, std::fmt types) or validated domain types (camino::Utf8Path, ruff_text_size::TextRange) to enforce type-level constraints

In scope:
- Public API functions in lib.rs, diagnostic.rs, parser.rs, matcher.rs that accept external input
- Functions processing markdown content, code blocks, file paths, and diagnostic data
- Environment variable access and file system operations
- Text range and offset calculations exposed through public interfaces

Out of scope:
- Internal helper functions that operate on already-validated data
- Private module implementation details not exposed in public API
- Test code and mock implementations
- Third-party library internals (ruff_db, colored, serde)

Exceptions:
- EXC-001: Performance-critical internal paths where input has been validated at API boundary

## Rationale

- The evidence shows consistent use of Rust standard library validation types (std::ops::Range, std::borrow::Cow, std::fmt) across 4 files, indicating an established pattern for type-safe input handling
- Domain-specific validation types (camino::Utf8Path, ruff_text_size::TextRange, ruff_source_file::OneIndexed) provide additional semantic constraints beyond basic Rust types, preventing common errors in file path and text offset handling
- The pattern leverages Rust's type system to enforce validation at compile time rather than relying on runtime checks, reducing the likelihood of validation bypass vulnerabilities
- Explicit Result handling for environment variables and Option-returning collection access (get, iter) demonstrates defensive programming against missing or malformed data

## Consequences

Positive:
- Type-level validation prevents entire classes of vulnerabilities (path traversal, buffer overflows, format string attacks) at compile time
- Consistent use of validated types across modules creates a uniform security posture and reduces cognitive load for developers
- Rust's ownership system combined with std::borrow::Cow enables zero-copy validation where possible, maintaining performance
- Explicit error handling with Result and Option types makes failure modes visible and forces callers to handle edge cases

Negative:
- Additional type conversions at API boundaries may introduce minor performance overhead compared to raw string handling
- Developers must learn domain-specific validation types (camino, ruff_text_size) beyond standard Rust types
- Type-heavy APIs may be more verbose and require more boilerplate for simple operations
- Interoperability with libraries expecting raw String or &str requires explicit conversion logic

## Alternatives

- Runtime validation using manual checks (regex, length bounds, character whitelists) on raw String inputs (rejected)
  Rejected because: Runtime validation is error-prone, easily bypassed if checks are incomplete, and provides no compile-time guarantees. Evidence shows preference for type-level validation.
  When valid: May be necessary for complex validation logic that cannot be expressed in type system (e.g., business rules, cross-field validation)
- Use third-party validation frameworks (validator crate, garde) for declarative validation rules (rejected)
  Rejected because: Evidence shows direct use of Rust standard library and domain types rather than validation frameworks. Type-level validation is preferred for this codebase.
  When valid: Appropriate for complex validation scenarios with many rules, or when validation logic needs to be serialized/shared
- Accept raw inputs and validate at point of use rather than at API boundary (rejected)
  Rejected because: Violates defense-in-depth principle and requires every consumer to implement validation. Evidence shows validation at API boundary using typed parameters.
  When valid: Only for internal private functions where caller has already validated input

## Risks

- Incomplete validation coverage if new input sources are added without applying validation types
  Mitigation: Establish code review checklist requiring validated types for all public API parameters. Use clippy lints to detect raw String in public signatures.
  Owner: Engineering team, security reviewers
- Validation bypass through unsafe code blocks or transmute operations that circumvent type system
  Mitigation: Minimize unsafe code usage, require security review for all unsafe blocks, audit for transmute operations in CI
  Owner: Engineering team, security reviewers
- Performance degradation from excessive type conversions and allocations at API boundaries
  Mitigation: Use std::borrow::Cow for zero-copy validation where possible, benchmark critical paths, document performance exception process
  Owner: Engineering team, performance team

## Implementation Notes

- Wrap all file path parameters in camino::Utf8Path at public API boundaries to ensure UTF-8 validity and enable safe path manipulation
- Use ruff_text_size::TextRange and ruff_source_file::OneIndexed for all text offset operations to prevent out-of-bounds access and off-by-one errors
- Prefer std::borrow::Cow<str> over String for input parameters to allow zero-copy validation when input is already owned
- Handle environment variable access with explicit Result matching and validate content (e.g., parse as expected type) before use
- Use .get() and .iter() methods for collection access in public APIs rather than indexing to return Option types and avoid panics

## Continuation Context


Verify commands:
- grep -r 'pub fn.*(&str\|String)' crates/mdtest/src/*.rs | grep -v 'Utf8Path\|TextRange\|Cow' || echo 'No unvalidated string parameters in public APIs'
- grep -r 'env::var' crates/mdtest/src/*.rs | grep -v 'match\|unwrap_or\|ok()' || echo 'All env::var calls handle Result explicitly'
- cargo clippy -- -W clippy::indexing_slicing -W clippy::unwrap_used 2>&1 | grep -c 'crates/mdtest/src' || echo 'No unsafe indexing or unwrapping in mdtest'

Accept when:
- All public API functions accepting external input use validated types (Utf8Path, TextRange, OneIndexed, Cow) rather than raw String or &str
- Environment variable access uses explicit Result handling with validation before use
- Collection access in public APIs uses Option-returning methods (.get, .iter) rather than panicking operations
- Clippy lints for indexing_slicing and unwrap_used produce no warnings in mdtest crate

## Enforcement

- Verified by: Code review checklist requiring validated types for all public API parameters
- Verified by: Clippy lints (clippy::indexing_slicing, clippy::unwrap_used) enforced in CI pipeline
- Verified by: Security-focused code review for all changes to public API surfaces
- Verified by: Automated grep patterns in CI checking for unvalidated String parameters in public functions
- Violation handling: CI pipeline fails if clippy lints detect unsafe indexing or unwrapping in public APIs
- Violation handling: Code review blocks merge if public API functions accept raw String/&str for structured data without validation
- Violation handling: Security team notified for review if violations are detected in security-sensitive code paths
- Violation handling: Post-merge violations trigger immediate remediation ticket and security assessment
- Exception process: Document performance requirements and benchmark data justifying exception
- Exception process: Obtain security review approval demonstrating validation occurs at earlier boundary
- Exception process: Add code comments documenting validation point and exception rationale
- Exception process: Record exception in security review log with expiration date for re-evaluation