# Use Cache Layer Pattern for Indexed Access to Parsed Test Blocks: Cache Layer Implementations

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate processes markdown files containing Python code blocks that require indexed retrieval during test execution and snapshot validation
- Test files contain multiple code blocks that must be accessed by position (index + 1) and by directive keys (MdtestDirective::ExpectPanic) during diagnostic matching
- The parser maintains a suite.files collection indexed by current_file_index and section.directives map for directive-based lookups
- Tracing operations require fast access to token ranges and diagnostic positions via start() offsets for error reporting and profiling

## Problem Statement

The mdtest testing framework requires efficient indexed and keyed access to parsed code blocks, directives, and file structures during test execution, diagnostic matching, and snapshot validation. Without a consistent cache layer pattern, repeated parsing or linear searches would degrade performance during tracing and profiling operations that need to correlate source positions with diagnostic ranges.

## Decision

1. SHOULD: Cache layer implementations SHOULD use Rust standard library collections (HashMap, Vec) or specialized indexing structures that provide O(1) or O(log n) access

## Policy Block

- SHOULD Cache layer implementations SHOULD use Rust standard library collections (HashMap, Vec) or specialized indexing structures that provide O(1) or O(log n) access

## Rationale

- Evidence shows consistent use of .get() methods across lib.rs, parser.rs, and matcher.rs for indexed and keyed access to code_blocks, directives, and files collections
- The pattern appears in tracing contexts where start() offsets are accessed (d.start(), backtick_offsets.start(), diagnostic_range.start()), indicating performance-sensitive operations
- Use of std::sync::LazyLock in matcher.rs demonstrates deferred initialization strategy for expensive lookup structures
- The 90.40% confidence across 3 files indicates a deliberate architectural choice rather than isolated implementation detail

## Consequences

Positive:
- Fast O(1) or O(log n) access to parsed structures during test execution and diagnostic matching eliminates need for repeated parsing
- Consistent .get() interface across code_blocks, directives, and files collections provides uniform access pattern
- Enables efficient tracing and profiling by providing direct access to token ranges and source positions
- LazyLock pattern defers initialization cost until first access, improving startup performance

Negative:
- Requires maintaining in-memory cache of parsed structures, increasing memory footprint proportional to test suite size
- Cache invalidation complexity if test files are modified during execution
- Additional complexity in managing index-to-structure mappings and type conversions (e.g., current_file_index.into())

## Alternatives

- Linear search through collections on each access (rejected)
  Rejected because: Would degrade performance during tracing operations that require frequent position lookups and diagnostic correlation
  When valid: Only viable for very small test suites with single-digit code block counts
- Re-parse markdown files on each code block access (rejected)
  Rejected because: Parsing overhead would be prohibitive for test execution and would prevent efficient tracing/profiling
  When valid: Never viable for production use; only acceptable for prototyping
- Database-backed cache with persistent storage (deferred)
  Rejected because: Adds external dependency and I/O overhead not justified by current requirements
  When valid: Could be reconsidered if test suite size exceeds available memory or if cross-process caching is needed

## Risks

- Memory exhaustion with very large test suites containing thousands of code blocks
  Mitigation: Implement cache size limits and LRU eviction policy if memory pressure is detected; monitor memory usage in CI
  Owner: mdtest maintainers
- Stale cache data if test files are modified during execution
  Mitigation: Document that mdtest assumes immutable test files during execution; add file modification time checks if dynamic reloading is required
  Owner: engineering team
- Index out-of-bounds errors if cache access patterns assume incorrect collection sizes
  Mitigation: Use .get() methods that return Option types rather than direct indexing; validate indices before access
  Owner: engineering team

## Implementation Notes

- Use HashMap for directive lookups (section.directives.get()) and Vec for indexed collections (code_blocks.get(), files.get())
- Wrap expensive initialization in LazyLock as demonstrated in matcher.rs for regex compilation or other one-time setup
- Ensure all cache access uses .get() methods returning Option types to handle missing keys/indices gracefully
- Provide start() offset methods on cached structures to support tracing operations that correlate source positions with diagnostic ranges

## Continuation Context


Verify commands:
- grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files)\.get' | wc -l
- grep -r 'LazyLock' crates/mdtest/src/ | wc -l
- rg 'fn start\(\)' crates/mdtest/src/ --count

Accept when:
- At least 5 instances of .get() method calls on code_blocks, directives, or files collections are found
- LazyLock usage is detected in at least one file for deferred initialization
- Multiple start() offset methods are available for tracing operations

## Enforcement

- Verified by: Code review checks for .get() usage on collections rather than direct indexing
- Verified by: Grep-based verification in CI pipeline to count cache layer pattern usage
- Verified by: Performance benchmarks to ensure O(1) or O(log n) access times
- Violation handling: Code review feedback requesting refactor to use .get() methods
- Violation handling: Performance regression tests fail if linear search patterns are introduced
- Violation handling: Documentation updates to clarify cache layer requirements
- Exception process: Document justification for alternative access pattern in code comments
- Exception process: Obtain approval from mdtest maintainers for deviations
- Exception process: Add performance benchmarks demonstrating acceptable performance characteristics