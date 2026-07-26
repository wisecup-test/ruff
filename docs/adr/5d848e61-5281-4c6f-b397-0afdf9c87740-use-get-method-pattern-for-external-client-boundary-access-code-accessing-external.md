# Use .get() Method Pattern for External Client Boundary Access: Code Accessing External

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate implements a markdown-based testing framework that parses code blocks, executes tests, and validates diagnostics against expected outputs
- Test execution requires safe access to collections (code_blocks, directives, files) where requested indices or keys may not exist, necessitating Option-returning access patterns
- The codebase uses .get() methods extensively across lib.rs, parser.rs, and matcher.rs to access external data structures (test files, directives, diagnostic tokens) without panicking
- Tracing and profiling operations require safe boundary traversal when accessing range start positions, token offsets, and backtick positions in parsed content
- The pattern coordinates with tracing infrastructure (tracing::error!) and colored output (Colorize) to provide observable failure modes when external client boundaries return None

## Problem Statement

When accessing external client data structures (test file collections, directive maps, token ranges) in a testing and diagnostic framework, direct indexing operations can panic on missing keys or out-of-bounds indices, causing test runner failures and obscuring the actual test failures being diagnosed. A safe access pattern is needed that returns Option types to enable graceful handling of missing data while maintaining observability through tracing.

## Decision

1. MUST: Code accessing external client collections (test files, directives, parsed tokens) MUST use .get() methods that return Option types rather than direct indexing operations

## Policy Block

- MUST Code accessing external client collections (test files, directives, parsed tokens) MUST use .get() methods that return Option types rather than direct indexing operations

In scope:
- Collection access in mdtest crate modules: lib.rs, parser.rs, matcher.rs
- Test file code_blocks vector access
- Directive map lookups (MdtestDirective keys)
- Suite files collection access by index
- Token range and offset boundary access in parsed content
- Regex capture group access (caps.get(0))

Out of scope:
- Internal data structure access where indices are guaranteed valid by construction
- Standard library collection access outside the mdtest crate
- Direct field access on owned structures
- Iterator operations that inherently handle empty collections

## Rationale

- The evidence shows consistent use of .get() across three core modules (lib.rs, parser.rs, matcher.rs) with 90.40% confidence, indicating an established architectural pattern
- Safe boundary access enables the test framework to distinguish between test failures (expected) and framework failures (panics), improving diagnostic quality
- The pattern integrates with existing observability infrastructure (tracing::error!, colored output) to provide visibility into boundary access failures
- Option-returning access allows graceful degradation and explicit error handling in test execution paths

## Consequences

Positive:
- Test runner stability improves as missing data returns None rather than panicking
- Diagnostic output remains clear and actionable when boundary access fails
- Integration with tracing infrastructure provides observable failure modes for debugging
- Pattern consistency across modules reduces cognitive load for maintainers

Negative:
- Additional Option unwrapping logic increases code verbosity in access paths
- Performance overhead from bounds checking on every .get() call (though typically negligible)
- Developers must remember to handle None cases explicitly rather than relying on panic behavior

## Alternatives

- Use direct indexing with expect() messages for better panic diagnostics (rejected)
  Rejected because: Panics in test framework code obscure actual test failures and prevent graceful error reporting through tracing infrastructure
  When valid: Only valid for internal collections where indices are guaranteed valid by type system invariants
- Use try_get() or checked_get() wrapper methods that return Result instead of Option (rejected)
  Rejected because: Standard library .get() returning Option is idiomatic Rust and integrates naturally with existing error handling patterns; Result would add unnecessary error type complexity
  When valid: Valid when detailed error context about why access failed is required for diagnostics
- Pre-validate all indices and keys before access, then use direct indexing (rejected)
  Rejected because: Duplicates bounds checking logic and increases code complexity; .get() provides validation and access in a single operation
  When valid: Valid in performance-critical loops where validation can be hoisted outside the loop

## Risks

- Silent failures if None results from .get() are not properly handled or logged
  Mitigation: Enforce tracing of None results in code review; add linting rules to detect unhandled Option values from .get() calls
  Owner: mdtest maintainers
- Inconsistent application of pattern across new modules or refactored code
  Mitigation: Document pattern in module-level comments; include examples in contribution guidelines; use clippy lints to encourage .get() over indexing
  Owner: engineering team
- Performance degradation in hot paths due to repeated bounds checking
  Mitigation: Profile critical paths; cache .get() results in local variables; consider pre-validation for performance-critical loops
  Owner: performance team

## Implementation Notes

- Use .get() for all external collection access: test_file.code_blocks.get(index), suite.files.get(file_index), directives.get(&key)
- Chain .get() with .map() or match for immediate processing: caps.get(0).map(|m| m.as_str())
- Log None results using tracing::error! with context about what was being accessed and why
- For range operations, access the collection element first with .get(), then call .start() or other range methods on the unwrapped value
- Consider using if let Some(value) = collection.get(key) for simple conditional access patterns

## Continuation Context


Verify commands:
- grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files|caps)' | wc -l
- grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -v '.get(' | grep -E '(code_blocks|directives|files)' || echo 'No direct indexing found'
- cargo clippy --package mdtest -- -W clippy::indexing_slicing

Accept when:
- All external collection access in lib.rs, parser.rs, and matcher.rs uses .get() methods
- No direct indexing operations (collection[index]) exist for external client data structures
- Clippy indexing_slicing lint passes for the mdtest package

## Enforcement

- Verified by: Clippy lint clippy::indexing_slicing enabled in CI for mdtest crate
- Verified by: Code review checklist includes verification of .get() usage for external collections
- Verified by: Automated grep checks in CI verify no direct indexing of known external collections
- Violation handling: CI build fails if clippy::indexing_slicing lint detects violations
- Violation handling: Code review blocks merge if direct indexing of external collections is found
- Violation handling: Existing violations are tracked as technical debt items with priority based on panic risk
- Exception process: Document exception rationale in code comment explaining why direct indexing is safe
- Exception process: Add #[allow(clippy::indexing_slicing)] attribute with justification
- Exception process: Obtain approval from two mdtest maintainers for exception