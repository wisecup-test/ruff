# Adopt Optional Cache Layer Pattern for Test File Code Block Retrieval: Domain Models That

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate implements a markdown-based testing framework that parses test files containing code blocks and executes them with diagnostic matching capabilities
- Test execution requires frequent retrieval of code blocks by index from parsed test file structures, with optional access patterns using .get() methods that return Option types
- The codebase uses Rust's standard library collections (HashMap, Vec) to store parsed directives, file references, and code block sequences that need indexed or keyed access
- Three core modules (lib.rs, parser.rs, matcher.rs) demonstrate consistent use of optional retrieval patterns for accessing cached parsed structures including test files, directives, and regex captures

## Problem Statement

When implementing domain models for test file parsing and execution, the system needs a consistent approach to retrieve cached parsed structures (code blocks, directives, file references) that may or may not exist at runtime, while maintaining type safety and avoiding panics on missing data.

## Decision

1. MUST: Domain models that cache parsed test structures MUST use optional retrieval methods (.get()) that return Option types rather than panicking accessors

## Policy Block

- MUST Domain models that cache parsed test structures MUST use optional retrieval methods (.get()) that return Option types rather than panicking accessors

## Rationale

- The evidence shows consistent use of optional retrieval across three core modules: test_file.code_blocks.get(index + 1), self.suite.files.get(current_file_index.into()), self.directives.get(&directive), and caps.get(0)
- This pattern prevents runtime panics when accessing cached structures that may not exist due to parsing failures, invalid indices, or missing configuration
- The approach aligns with Rust's type system guarantees and the domain's need to handle incomplete or malformed test files gracefully
- The 90.40% confidence across 3 files indicates this is an established architectural pattern rather than isolated implementation detail

## Consequences

Positive:
- Type-safe access to cached domain structures eliminates entire classes of index-out-of-bounds and null pointer panics
- Explicit Option handling forces developers to consider missing data scenarios at compile time
- Consistent retrieval patterns across modules improve code readability and maintainability
- Graceful degradation when test files are malformed or incomplete enhances robustness

Negative:
- Optional return types require additional pattern matching or unwrapping logic at call sites
- Performance overhead of bounds checking on every retrieval operation, though typically negligible
- Increased verbosity compared to direct indexing or panicking accessors
- Potential for silent failures if Option::None cases are not properly handled by callers

## Alternatives

- Use direct indexing with panicking accessors (e.g., vec[index], map[key]) (rejected)
  Rejected because: Direct indexing causes runtime panics on invalid indices or missing keys, which is unacceptable for a testing framework that must handle malformed input gracefully
  When valid: Only appropriate in contexts where indices/keys are guaranteed valid by prior validation
- Use Result types instead of Option for cache retrieval to provide error context (rejected)
  Rejected because: Missing cache entries are expected conditions rather than errors; Option semantics better represent the domain where absence is a valid state
  When valid: When cache misses indicate system errors rather than normal operational conditions
- Implement custom cache wrapper types with domain-specific retrieval methods (deferred)
  Rejected because: Not rejected; could provide better ergonomics but adds complexity
  When valid: If retrieval patterns become more complex or require additional domain logic beyond simple optional access

## Risks

- Developers may use .unwrap() or .expect() on Option returns, reintroducing panic risks
  Mitigation: Enforce clippy lints (unwrap_used, expect_used) in CI and document proper Option handling patterns
  Owner: engineering team
- Silent failures if None cases are matched but not properly handled with error reporting
  Mitigation: Implement comprehensive logging/tracing for cache misses and establish testing patterns that verify error paths
  Owner: engineering team
- Inconsistent application of pattern across new modules as codebase grows
  Mitigation: Document pattern in architecture guidelines and include in code review checklist for new domain model implementations
  Owner: engineering team

## Implementation Notes

- Use Vec::get() for indexed access to code block collections rather than direct indexing with []
- Use HashMap::get() or BTreeMap::get() for keyed access to directive and configuration caches
- Handle Option returns with match expressions or combinators (map, and_then, unwrap_or) rather than unwrap()
- Consider using the ? operator with Option in functions that return Option to propagate None values ergonomically

## Continuation Context


Verify commands:
- grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files|caps)\.get\(' | wc -l
- ! grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -E '(code_blocks|directives|files)\[' || echo 'Found direct indexing'
- cargo clippy -- -W clippy::unwrap_used -W clippy::expect_used 2>&1 | grep -c 'warning:' || echo '0'

Accept when:
- All cache retrieval operations in mdtest modules use .get() methods returning Option types
- No direct indexing operations found on cached collections (code_blocks, directives, files)
- Clippy lints for unwrap_used and expect_used produce zero warnings in mdtest crate

## Enforcement

- Verified by: Automated CI checks running cargo clippy with unwrap_used and expect_used lints enabled
- Verified by: Code review checklist requiring verification of optional access patterns for new domain models
- Verified by: Grep-based verification commands in CI pipeline checking for .get() usage patterns
- Violation handling: CI pipeline fails if direct indexing is detected on cached collections
- Violation handling: Clippy warnings for unwrap/expect usage are treated as errors in CI
- Violation handling: Code review blocks merge if optional retrieval patterns are not followed
- Exception process: Exceptions require explicit justification in code comments explaining why direct access is safe
- Exception process: Architecture review approval needed for exceptions in core domain model modules
- Exception process: Document approved exceptions in ADR amendments with rationale and scope limitations