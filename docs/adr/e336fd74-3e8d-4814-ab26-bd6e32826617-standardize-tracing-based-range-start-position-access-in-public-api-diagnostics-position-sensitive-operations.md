# Standardize Tracing-Based Range Start Position Access in Public API Diagnostics: Position Sensitive Operations

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate implements diagnostic reporting and test execution with position-aware error handling across multiple modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs)
- Diagnostic position tracking requires consistent access to range start positions for error reporting, token navigation, and backtick offset calculation
- The codebase uses ruff_db diagnostic infrastructure (ruff_db::diagnostic::Diagnostic, ruff_text_size::TextRange, ruff_source_file::OneIndexed) requiring standardized range access patterns
- Public API contracts expose position-sensitive operations (run, write_error, write_inconsistency, parse, match_file) that depend on reliable range start extraction
- Observability requirements include tracing::error! logging and position-based diagnostic filtering across test file code blocks

## Problem Statement

Public API diagnostic operations require consistent, traceable access to text range start positions across multiple modules, but without standardized patterns for range.start() invocation and tracing integration, position-based error reporting becomes fragmented and difficult to debug in production diagnostic workflows.

## Decision

1. MUST: Position-sensitive operations exposed through public API contracts (run, write_error, write_inconsistency, parse, match_file) MUST invoke range.start() for position extraction

## Policy Block

- MUST Position-sensitive operations exposed through public API contracts (run, write_error, write_inconsistency, parse, match_file) MUST invoke range.start() for position extraction

In scope:
- All modules in crates/mdtest/src/ (lib.rs, diagnostic.rs, parser.rs, matcher.rs)
- Public API functions exposing diagnostic operations (run, write_error, write_inconsistency, parse, match_file)
- Code paths using ruff_db::diagnostic::Diagnostic and ruff_text_size::TextRange
- Token range navigation and backtick offset calculation logic

Out of scope:
- Internal range manipulation not exposed through public APIs
- Test-only diagnostic helpers without production usage
- Range end position access patterns (covered by separate conventions)

## Rationale

- Evidence shows consistent .start() method invocation across 4 files with 90.48% confidence, indicating an established pattern for position extraction
- The pattern coordinates with ruff_db diagnostic infrastructure (ruff_db::diagnostic::Diagnostic, ruff_text_size::TextRange, ruff_source_file::OneIndexed), requiring standardized access for interoperability
- Public API contracts (run, write_error, write_inconsistency, parse, match_file) expose position-sensitive operations that external clients depend on for diagnostic reporting
- Tracing integration (tracing::error!) requires consistent position data for observability in production diagnostic workflows

## Consequences

Positive:
- Consistent position extraction pattern across all diagnostic modules improves code maintainability and reduces position-related bugs
- Standardized range.start() usage enables reliable integration with ruff_db diagnostic infrastructure
- Tracing integration provides production observability for position-based diagnostic operations
- Public API clients receive predictable position data format for error reporting and test result processing

Negative:
- Two-stage start() invocation pattern (parsed.tokens().token_range(diagnostic_range.start()).start()) increases cognitive load for token navigation
- Mandatory .start() method usage may introduce performance overhead if range positions are accessed multiple times without caching
- Tight coupling to ruff_db diagnostic types reduces flexibility for alternative diagnostic infrastructure

## Alternatives

- Use direct field access (range.start) instead of method invocation (range.start()) (rejected)
  Rejected because: Evidence shows consistent method invocation pattern across all 4 files; direct field access would break compatibility with ruff_text_size::TextRange API
  When valid: Only valid if migrating away from ruff_db diagnostic infrastructure entirely
- Implement custom Position wrapper type abstracting range.start() calls (rejected)
  Rejected because: Adds abstraction layer without evidence of need; current pattern works consistently across modules
  When valid: Valid if position caching or lazy evaluation becomes performance requirement
- Allow mixed position access patterns (start(), begin(), offset()) across modules (rejected)
  Rejected because: Inconsistent patterns would break public API contracts and ruff_db diagnostic interoperability
  When valid: Never valid for public API surface; may be acceptable for internal-only utilities

## Risks

- Performance degradation if range.start() is called repeatedly without caching in hot diagnostic paths
  Mitigation: Profile diagnostic operations and implement position caching (R-25-006) where measurements show overhead
  Owner: mdtest module maintainers
- Breaking changes if ruff_db diagnostic infrastructure modifies TextRange API surface
  Mitigation: Monitor ruff_db dependency updates and maintain integration tests for range.start() behavior
  Owner: engineering team
- Inconsistent tracing coverage if new diagnostic modules omit tracing::error! integration
  Mitigation: Document tracing requirements (R-25-003) and include tracing checks in code review checklist
  Owner: engineering team

## Implementation Notes

- Import ruff_text_size::TextRange and ruff_db::diagnostic::Diagnostic in all modules implementing diagnostic operations
- Use edit.range.start(), diagnostic_range.start(), backtick_offsets.start(), or offsets.start() depending on context
- For token navigation, follow two-stage pattern: parsed.tokens().token_range(diagnostic_range.start()).start()
- Integrate tracing::error! with position data for failed operations (e.g., 'Failed to write updated inline snapshots in: {err}')
- Consider caching start positions in local variables when accessed multiple times within same function scope

## Continuation Context


Verify commands:
- grep -r '\.start()' crates/mdtest/src/ | grep -E '(range|offset|diagnostic_range|backtick_offsets)' | wc -l
- grep -r 'pub fn' crates/mdtest/src/ | grep -E '(run|write_error|write_inconsistency|parse|match_file)' | wc -l
- grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

Accept when:
- All diagnostic modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) use .start() method for range position extraction
- Public API functions (run, write_error, write_inconsistency, parse, match_file) consistently invoke range.start() for position-sensitive operations
- At least 3 of 4 modules integrate tracing::error! logging with position data for failed diagnostic operations

## Enforcement

- Verified by: Automated grep pattern checks in CI verifying .start() method usage across mdtest modules
- Verified by: Code review checklist requiring range.start() pattern for new diagnostic operations
- Verified by: Integration tests validating position data consistency in public API responses
- Violation handling: CI build fails if new diagnostic code uses inconsistent position access patterns
- Violation handling: Code review blocks merge if public API functions lack range.start() invocation
- Violation handling: Runtime warnings logged via tracing::error! if position data validation fails
- Exception process: Document technical justification for alternative position access pattern in module-level comments
- Exception process: Obtain approval from mdtest module maintainers via GitHub issue discussion
- Exception process: Add exception to CI pattern checks with inline comment explaining rationale