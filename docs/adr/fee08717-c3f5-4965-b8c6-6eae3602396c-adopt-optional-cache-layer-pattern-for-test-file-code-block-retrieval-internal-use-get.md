# Adopt Optional Cache Layer Pattern for Test File Code Block Retrieval: Internal Use Get

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate implements a markdown-based testing framework that parses test files containing code blocks and executes them with diagnostic matching capabilities
- Test execution requires frequent access to parsed code block structures, directive configurations, and file metadata during diagnostic matching and snapshot comparison phases
- The parser module builds in-memory representations of test suites with indexed access to files, sections, and directives that are queried throughout the test lifecycle
- Optional retrieval patterns using .get() methods provide safe access to potentially missing test artifacts without panicking, supporting graceful degradation when expected structures are absent

## Problem Statement

Internal APIs within the mdtest testing framework need a consistent pattern for accessing parsed test artifacts (code blocks, directives, file metadata) that may or may not exist at runtime, while maintaining type safety and avoiding panic conditions during test execution and diagnostic processing.

## Decision

1. MUST: Internal APIs MUST use .get() methods with indexed or keyed access when retrieving optional test artifacts from cached collections (code_blocks, files, directives)

## Policy Block

- MUST Internal APIs MUST use .get() methods with indexed or keyed access when retrieving optional test artifacts from cached collections (code_blocks, files, directives)

In scope:
- Test file code block collections accessed during snapshot processing
- Test suite file collections accessed during parsing and execution
- Directive maps queried for configuration like MdtestDirective::ExpectPanic
- Indexed access to sequential code blocks (index + 1 patterns)

Out of scope:
- Direct field access to guaranteed-present structures
- Iterator-based traversal of collections
- Mutable access patterns for building test structures
- External API boundaries outside the mdtest crate

## Rationale

- The evidence shows consistent use of .get() methods across lib.rs (test_file.code_blocks.get(index + 1)), parser.rs (self.suite.files.get(), self.directives.get()), and matcher.rs (caps.get(0)), indicating an established pattern for optional retrieval
- The pattern supports the testing framework's need to handle incomplete or malformed test files gracefully without crashing during diagnostic processing
- Using Option types aligns with Rust's type system for representing potentially absent values, providing compile-time safety guarantees
- The pattern enables defensive programming in test execution where missing artifacts should be handled as test failures rather than framework panics

## Consequences

Positive:
- Type-safe access to potentially missing test artifacts prevents runtime panics during test execution
- Explicit Option handling forces developers to consider absence cases at compile time
- Consistent API surface across parser, matcher, and execution modules improves maintainability
- Graceful degradation allows partial test execution even when some artifacts are missing

Negative:
- Requires explicit None handling at every call site, increasing code verbosity
- May obscure logic errors where artifacts are unexpectedly missing due to parser bugs
- Performance overhead of Option wrapping for frequently accessed hot paths
- Potential for inconsistent error handling if different modules handle None differently

## Alternatives

- Use direct indexing with [] operator and expect() for required artifacts (rejected)
  Rejected because: Would cause panics on missing artifacts, making the testing framework fragile when processing malformed or incomplete test files
  When valid: Only valid for guaranteed-present structures established during initial parsing phase
- Return Result types with descriptive errors instead of Option (rejected)
  Rejected because: Adds error handling complexity when absence is a valid state rather than an error condition in many test scenarios
  When valid: Could be valid for APIs where absence indicates a recoverable error requiring user feedback
- Use lazy evaluation with OnceCell or LazyLock for computed cache entries (deferred)
  Rejected because: Evidence shows LazyLock usage in matcher.rs but not for the primary cache layer pattern
  When valid: Valid for expensive computations that should be cached after first access

## Risks

- Silent failures where None values are ignored instead of properly handled, masking test configuration errors
  Mitigation: Implement logging or warnings when expected artifacts return None, add integration tests verifying error paths
  Owner: mdtest maintainers
- Performance degradation from repeated .get() calls on large test suites with many code blocks
  Mitigation: Profile hot paths and consider caching frequently accessed artifacts in local variables, use iterators for bulk operations
  Owner: engineering team
- Inconsistent API patterns if new code uses unwrap() or expect() instead of proper Option handling
  Mitigation: Add clippy lints to detect unwrap/expect on cache layer APIs, document pattern in contribution guidelines
  Owner: engineering team

## Implementation Notes

- Use .get() for all HashMap, Vec, and collection access where the key or index may not exist
- Prefer combinators like .and_then(), .map(), or .unwrap_or_default() over explicit match when appropriate
- For sequential access patterns like index + 1, validate bounds before calling .get() or handle None gracefully
- Document which artifacts are guaranteed vs optional in struct field comments to guide API consumers

## Continuation Context


Verify commands:
- grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|files|directives)' | wc -l
- grep -r '\[.*\]' crates/mdtest/src/ | grep -v '.get(' | grep -E '(code_blocks|files|directives)' || echo 'No direct indexing found'
- cargo clippy --package mdtest -- -D clippy::unwrap_used -D clippy::expect_used

Accept when:
- All cache layer collection access uses .get() methods returning Option types
- No direct indexing with [] operator on code_blocks, files, or directives collections
- Clippy passes with unwrap_used and expect_used lints enabled for mdtest crate

## Enforcement

- Verified by: Automated clippy lints in CI pipeline checking for unwrap/expect usage
- Verified by: Code review checklist requiring Option handling for cache layer access
- Verified by: Integration tests covering None cases for all .get() call sites
- Violation handling: CI build fails if clippy detects unwrap/expect on cache layer collections
- Violation handling: Code review blocks merge if direct indexing is used without justification
- Violation handling: Runtime panics in test execution are treated as P1 bugs requiring immediate fix
- Exception process: Document justification in code comments explaining why direct access is safe
- Exception process: Add #[allow(clippy::unwrap_used)] with explanation for specific cases
- Exception process: Require approval from mdtest maintainers for exceptions to the pattern