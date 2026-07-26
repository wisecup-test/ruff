# Use Cache-Layer Pattern for Indexed Access to Parsed Test Structures: Indexed Access Parsed

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate processes markdown test files containing code blocks that require indexed access during test execution and snapshot validation
- Test file structures (code_blocks, directives, suite files) are parsed once and accessed multiple times via index-based lookups using .get() methods
- The pattern emerged across lib.rs, parser.rs, and matcher.rs where safe indexed access prevents panics when accessing potentially missing elements
- The codebase uses Option-returning .get() methods rather than direct indexing to handle cases where expected elements may not exist in parsed structures

## Problem Statement

Direct indexed access to parsed test structures (code blocks, directives, file collections) can cause runtime panics when indices are out of bounds or keys are missing, particularly during test execution where malformed or incomplete markdown files may be processed. A safe access pattern is needed to handle missing elements gracefully without compromising test reliability.

## Decision

1. MUST: All indexed access to parsed test structures (code_blocks, directives, suite files) MUST use .get() methods that return Option types rather than direct indexing operators

## Policy Block

- MUST All indexed access to parsed test structures (code_blocks, directives, suite files) MUST use .get() methods that return Option types rather than direct indexing operators

In scope:
- All access to test_file.code_blocks collections
- All access to section.directives and suite.files maps
- All access to parsed test structure collections indexed by position or key
- Regex capture group access via caps.get(0) in matcher.rs

Out of scope:
- Direct vector access where bounds are statically guaranteed by prior length checks
- Access to standard library collections outside the test parsing domain
- Internal iterator implementations where panic behavior is acceptable

Exceptions:
- EXC-001: Index validity is guaranteed by immediately preceding length check or iterator bounds

## Rationale

- Evidence shows consistent use of .get() methods across three core files (lib.rs, parser.rs, matcher.rs) for accessing test_file.code_blocks, section.directives, suite.files, and regex captures
- The pattern prevents panics when processing malformed markdown files or when test directives reference non-existent blocks or files
- Option-returning access aligns with Rust's safety guarantees and enables graceful degradation in test validation scenarios
- The 90.40% confidence across 3 files indicates this is an established pattern rather than isolated defensive coding

## Consequences

Positive:
- Eliminates runtime panics from out-of-bounds access to parsed test structures
- Enables graceful error handling when markdown files are malformed or incomplete
- Provides clear failure points with Option types that force explicit handling of missing elements
- Aligns with Rust idioms for safe collection access and error propagation

Negative:
- Adds verbosity to code with explicit Option handling at every access point
- May obscure logic bugs where missing elements indicate parser failures rather than expected conditions
- Requires developers to distinguish between 'missing is expected' vs 'missing is a bug' scenarios
- Increases cognitive load for understanding when None is acceptable vs when it should be an error

## Alternatives

- Use direct indexing with panics and rely on comprehensive test coverage to catch invalid indices (rejected)
  Rejected because: Panics in test infrastructure are unacceptable as they prevent proper error reporting and make debugging harder when processing user-provided markdown files
  When valid: Never valid for user-facing test file processing
- Validate all indices upfront during parsing and guarantee validity for subsequent access (rejected)
  Rejected because: Upfront validation cannot account for all access patterns, particularly when indices are computed dynamically (e.g., index + 1) or when directives reference other files
  When valid: Could be valid for simple linear access patterns but insufficient for cross-references
- Use Result types instead of Option to provide richer error context at access time (deferred)
  Rejected because: Not rejected; could be considered as an enhancement to provide better error messages, but Option is sufficient for current needs
  When valid: Valid if error diagnostics need to distinguish between different failure modes

## Risks

- Silent failures where None is handled with default values but actually indicates a parser bug
  Mitigation: Use explicit error logging when None is unexpected; prefer ? operator or explicit error returns over unwrap_or defaults
  Owner: mdtest maintainers
- Inconsistent application of the pattern leading to some direct indexing remaining in the codebase
  Mitigation: Add clippy lint configuration to warn on direct indexing of test structure collections; document pattern in CONTRIBUTING.md
  Owner: engineering team
- Performance overhead from repeated bounds checking in hot loops during test execution
  Mitigation: Profile test execution; consider caching validated indices or using iterators instead of indexed access in performance-critical paths
  Owner: performance team

## Implementation Notes

- Replace all instances of collection[index] with collection.get(index) for test_file.code_blocks, section.directives, and suite.files
- Use pattern matching or ? operator for error propagation when None indicates a failure condition
- Use unwrap_or, unwrap_or_else, or unwrap_or_default only when None represents a valid state with a sensible default
- Add tracing::warn! or tracing::error! calls when None is unexpected to aid debugging of parser issues

## Continuation Context


Verify commands:
- grep -r '\.code_blocks\[' crates/mdtest/src/ && echo 'Found direct indexing' || echo 'No direct indexing found'
- grep -r '\.directives\[' crates/mdtest/src/ && echo 'Found direct indexing' || echo 'No direct indexing found'
- rg '\.get\([^)]+\)' crates/mdtest/src/ | wc -l

Accept when:
- All access to code_blocks, directives, and suite.files collections uses .get() methods returning Option
- No unwrap() or expect() calls on .get() results without justifying comments
- Grep commands for direct indexing patterns return no matches in mdtest source files

## Enforcement

- Verified by: Code review checklist item for safe collection access patterns
- Verified by: Clippy lint configuration to warn on direct indexing of known test structure types
- Verified by: CI pipeline grep checks for direct indexing patterns in mdtest crate
- Violation handling: CI build fails if direct indexing patterns are detected in new code
- Violation handling: Code review blocks merge if unsafe access patterns are introduced without justification
- Violation handling: Existing violations are tracked in technical debt backlog for remediation
- Exception process: Developer documents why direct indexing is safe with explicit comment referencing bounds guarantee
- Exception process: Code reviewer approves exception based on static analysis of bounds checking
- Exception process: Exception is recorded in code with #[allow(clippy::indexing_slicing)] and justification comment