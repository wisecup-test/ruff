# Adopt .get() Pattern for External Client Boundary Access in Testing Infrastructure: Access External Client

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest testing infrastructure processes markdown test files containing code blocks that must be validated against expected diagnostics and outputs
- Test execution requires safe access to collections (code_blocks, directives, files) where requested indices or keys may not exist, necessitating explicit Option handling
- The codebase uses Rust's standard library collection access patterns across three core modules (lib.rs, parser.rs, matcher.rs) that handle test parsing, execution, and result matching
- External client boundaries exist between the test runner and parsed test data structures, requiring defensive access patterns to prevent panics on missing elements

## Problem Statement

Testing infrastructure must safely access elements from collections representing external test data without panicking when indices or keys are absent, while maintaining clear error handling paths for test validation failures versus missing data scenarios.

## Decision

1. MUST: All access to external client data collections (code_blocks, directives, files) MUST use .get() methods that return Option types rather than direct indexing

## Policy Block

- MUST All access to external client data collections (code_blocks, directives, files) MUST use .get() methods that return Option types rather than direct indexing

In scope:
- All code in crates/mdtest/src/ that accesses parsed test file data structures
- Collection access patterns for code_blocks, directives, files, and suite data
- Regex capture group access in matcher.rs
- Any boundary crossing between test runner and external test data

Out of scope:
- Internal data structure access within a single parsing operation where bounds are guaranteed
- Standard library collection usage outside the mdtest crate
- Access patterns in other testing frameworks or crates

## Rationale

- The evidence shows consistent use of .get() across three core modules (test_file.code_blocks.get(index + 1), self.section.directives.get(MdtestDirective::ExpectPanic), self.suite.files.get(current_file_index.into()), caps.get(0)), indicating an established pattern for safe boundary access
- Rust's type system enforces Option handling at compile time, making .get() a zero-cost abstraction that prevents runtime panics while maintaining explicit error handling
- The pattern aligns with the boundaries.external_clients facet detected in the IR evidence, where test data originates from external markdown files and must be accessed defensively
- Using .get() provides clear semantics: None indicates missing data (expected condition), while Some(value) enables validation logic to proceed

## Consequences

Positive:
- Eliminates runtime panics from out-of-bounds access or missing keys when processing malformed or incomplete test files
- Provides explicit Option types that force developers to handle missing data cases at compile time
- Creates consistent error handling patterns across the testing infrastructure
- Enables graceful degradation when test files have unexpected structure

Negative:
- Requires additional boilerplate for Option unwrapping and error handling compared to direct indexing
- May obscure logic flow with nested match or if-let statements when multiple .get() calls are chained
- Slightly more verbose code compared to languages with null-safe navigation operators

## Alternatives

- Use direct indexing with panic recovery via catch_unwind (rejected)
  Rejected because: Panic recovery is expensive, unclear in intent, and violates Rust idioms for error handling; makes it difficult to distinguish between programming errors and expected missing data
  When valid: Never appropriate for external data access in production code
- Pre-validate all indices and keys before access (rejected)
  Rejected because: Requires duplicate bounds checking (once for validation, once for access) and creates TOCTOU race conditions in concurrent scenarios; less idiomatic than Option-based access
  When valid: Only when validation logic needs to report multiple missing elements before attempting access
- Use custom Result types with detailed error variants for each access failure (deferred)
  Rejected because: Adds complexity without clear benefit for simple missing-data scenarios; Option is sufficient for boundary access
  When valid: When detailed error context is required for debugging complex test failures or when multiple failure modes need distinct handling

## Risks

- Developers may use .unwrap() or .expect() after .get(), reintroducing panic risk and defeating the purpose of safe access
  Mitigation: Enforce clippy lints (unwrap_used, expect_used) in CI for the mdtest crate; code review focus on Option handling patterns
  Owner: engineering team
- Inconsistent error messages when None is encountered may make debugging test failures difficult
  Mitigation: Establish standard error message templates that include context (file, line, expected element type) when .get() returns None
  Owner: engineering team
- Performance overhead from repeated bounds checking if .get() is called multiple times on the same index
  Mitigation: Cache .get() results in local variables when the same element is accessed multiple times; rely on compiler optimizations for simple cases
  Owner: engineering team

## Implementation Notes

- Use pattern matching (if let Some(value) = collection.get(key)) for single access with immediate handling
- For chained access, consider the ? operator with Option or use and_then/map combinators to avoid nested matches
- When .get() returns None, log the missing key/index and file context before returning an error to aid debugging
- In matcher.rs, apply the same pattern to regex capture groups (caps.get(0)) to handle malformed input gracefully

## Continuation Context


Verify commands:
- grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -v '.get(' | grep -v '// ' | grep -v 'vec!\[' | grep -v 'array\[' || echo 'No direct indexing found'
- rg '\.get\(' crates/mdtest/src/ --count
- cargo clippy --package mdtest -- -D clippy::unwrap_used -D clippy::expect_used

Accept when:
- All collection access in crates/mdtest/src/ uses .get() methods with explicit Option handling
- No direct indexing operations (collection[index]) exist on external client data structures
- Clippy lints for unwrap_used and expect_used pass without violations in the mdtest crate

## Enforcement

- Verified by: Automated clippy lints in CI pipeline checking for unwrap_used and expect_used
- Verified by: Code review checklist item for Option handling in test infrastructure changes
- Verified by: Grep-based verification in CI to detect direct indexing patterns
- Violation handling: CI build fails if clippy lints detect unwrap/expect usage in mdtest crate
- Violation handling: Code review blocks merge if direct indexing is found on external client collections
- Violation handling: Existing violations must be refactored before new features are merged
- Exception process: Document justification in code comments explaining why direct access is safe (e.g., bounds guaranteed by prior validation)
- Exception process: Add #[allow(clippy::unwrap_used)] with detailed explanation for specific cases
- Exception process: Require approval from two reviewers for any exception