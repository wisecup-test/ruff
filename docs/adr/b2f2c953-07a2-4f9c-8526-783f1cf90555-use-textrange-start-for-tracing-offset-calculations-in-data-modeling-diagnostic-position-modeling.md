# Use TextRange.start() for Tracing Offset Calculations in Data Modeling: Diagnostic Position Modeling

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate processes markdown test files containing Python code blocks and diagnostics, requiring precise text offset tracking for error reporting and snapshot matching
- Text ranges from ruff_text_size::TextRange and ruff_db diagnostic structures provide start/end boundaries that must be converted to absolute offsets for line/column calculations
- Multiple modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) independently perform offset calculations using the .start() method on range-like structures
- The codebase uses ruff_db and ruff_source_file libraries which provide TextRange and OneIndexed types for source location modeling
- Observability requirements demand accurate position tracking for diagnostic output, GitHub annotations, and inline snapshot updates

## Problem Statement

When modeling source code locations and diagnostic positions across multiple modules, inconsistent approaches to extracting text offsets from range structures lead to maintenance burden, potential off-by-one errors, and difficulty reasoning about position calculations in tracing and error reporting workflows.

## Decision

1. SHOULD: Diagnostic position modeling SHOULD use ruff_source_file::OneIndexed for line/column representation and convert to zero-based offsets via TextRange.start() when needed

## Policy Block

- SHOULD Diagnostic position modeling SHOULD use ruff_source_file::OneIndexed for line/column representation and convert to zero-based offsets via TextRange.start() when needed

In scope:
- Text offset calculations in mdtest crate modules: lib.rs, diagnostic.rs, parser.rs, matcher.rs
- Diagnostic range to line/column conversions using ruff_db and ruff_source_file types
- Token range lookups and backtick offset calculations for code block parsing
- Error reporting and tracing output that requires absolute text positions
- Inline snapshot range updates and GitHub annotation formatting

Out of scope:
- End offset calculations or range length computations (use .end() or len() as appropriate)
- Line index structures from ruff_db::source::line_index (different API surface)
- Display formatting that does not require offset arithmetic
- Hash computations or serialization of range structures where the full range object is preserved

## Rationale

- The evidence shows consistent use of .start() across four modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) with 90.48% confidence, indicating an established pattern rather than isolated usage
- Using .start() provides a uniform interface across ruff_text_size::TextRange and std::ops::Range types, reducing cognitive load when working with different range representations
- The ruff_db and ruff_source_file libraries provide TextRange as the canonical type for source positions, and .start() is its primary accessor for offset extraction
- Standardizing on .start() prevents off-by-one errors that arise from manual offset arithmetic or inconsistent field access patterns

## Consequences

Positive:
- Uniform offset extraction pattern across all modules simplifies code review and reduces likelihood of position calculation bugs
- Compatibility with ruff_db diagnostic and source file APIs ensures seamless integration with upstream tooling
- Clear semantic distinction between start offset extraction (.start()) and other range operations (.end(), .len()) improves code readability
- Reduced maintenance burden when refactoring position-dependent code, as the pattern is consistent and searchable

Negative:
- Introduces dependency on ruff_text_size and std::ops types, requiring imports in modules that perform offset calculations
- Does not address end offset or range length calculations, requiring separate guidance for those operations
- May obscure performance characteristics if .start() involves computation rather than field access (though current evidence suggests it is a simple accessor)
- Developers unfamiliar with ruff_db conventions may expect zero-based vs one-based indexing without consulting OneIndexed documentation

## Alternatives

- Use direct field access (e.g., range.start or range.0) instead of .start() method (rejected)
  Rejected because: Direct field access breaks encapsulation and is not portable across TextRange and std::ops::Range types, which may have different internal representations
  When valid: Only valid for private internal structures where the range type is guaranteed and performance profiling shows .start() is a bottleneck
- Create a custom OffsetExtractor trait to abstract over different range types (rejected)
  Rejected because: Adds unnecessary abstraction layer when .start() already provides a common interface across the range types used in the codebase
  When valid: Valid if the codebase expands to include range types from other libraries that do not provide a .start() method
- Store offsets as separate fields rather than computing from ranges (deferred)
  Rejected because: Would require significant refactoring of diagnostic and parser structures, and may introduce data consistency issues between stored offsets and ranges
  When valid: Valid if profiling shows .start() calls are a performance bottleneck in hot paths, or if offset calculations become more complex

## Risks

- Developers may confuse zero-based TextRange offsets with one-based OneIndexed line/column numbers, leading to off-by-one errors in conversions
  Mitigation: Document the distinction in module-level comments and provide helper functions for common conversions between offset and line/column representations
  Owner: mdtest crate maintainers
- Future changes to ruff_text_size::TextRange API could break the .start() method signature or semantics
  Mitigation: Pin ruff_text_size version in Cargo.toml and monitor upstream changes; add integration tests that verify offset calculation behavior
  Owner: engineering team
- Performance degradation if .start() is not a simple field accessor and is called repeatedly in tight loops
  Mitigation: Profile offset calculation hot paths and cache start offsets in local variables when the same range is queried multiple times
  Owner: engineering team

## Implementation Notes

- Import ruff_text_size::TextRange in modules that perform offset calculations, even if using std::ops::Range, to establish consistent naming conventions
- When converting diagnostic ranges to line/column positions, use ruff_db::source::line_index to obtain a LineIndex, then call line_index.line_start() with the result of diagnostic_range.start()
- For token range lookups, use the pattern: parsed.tokens().token_range(diagnostic_range.start()).start() to extract the token-relative offset
- Add inline comments when caching start offsets (e.g., let start_offset = range.start(); // Cache for multiple uses) to clarify intent
- Consider adding a clippy lint or custom lint rule to flag direct field access on range types in favor of .start() method calls

## Continuation Context


Verify commands:
- grep -r '\.start()' crates/mdtest/src/ | grep -E '(range|offset|diagnostic_range|backtick_offsets)' | wc -l
- rg 'use ruff_text_size::TextRange' crates/mdtest/src/
- cargo test --package mdtest -- --nocapture 2>&1 | grep -i 'offset\|position\|range'

Accept when:
- All four modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) use .start() for offset extraction from range structures
- No direct field access patterns (e.g., range.start, range.0) are present in offset calculation code paths
- Test suite passes with correct line/column reporting in diagnostic output and GitHub annotations

## Enforcement

- Verified by: Code review checklist requiring .start() method usage for offset extraction
- Verified by: Grep-based CI check scanning for .start() usage in offset calculation contexts
- Verified by: Unit tests validating diagnostic position accuracy against known test fixtures
- Violation handling: PR comments requesting refactoring to use .start() method instead of direct field access
- Violation handling: CI warning (non-blocking) if grep patterns detect potential violations
- Violation handling: Post-merge refactoring tickets for violations discovered in code review
- Exception process: Document exception rationale in inline comment explaining why .start() cannot be used
- Exception process: Obtain approval from mdtest crate maintainer for performance-critical hot paths
- Exception process: Add test coverage demonstrating correctness of alternative approach