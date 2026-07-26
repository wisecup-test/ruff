# Enforce std Library Input Validation for Internal API Boundaries: Internal Use Std

These rules are ALWAYS ACTIVE for all functions in mdtest crate modules (lib.rs, parser.rs, matcher.rs) that accept external input from markdown files, environment variables, file paths, and diagnostic ranges.

### Rules

- **R-STD-001** MAY: Internal APIs MAY use std::cmp::Ordering for validation logic requiring comparison semantics.
- **R-STD-002** MUST: All public API functions accepting external input use Utf8Path, Cow, or Range types with explicit validation.
- **R-STD-003** MUST: Validation error types capture backtraces using std::backtrace::Backtrace::capture() and check BacktraceStatus before formatting.
- **R-STD-004** MUST: Use std::borrow::Cow<'_, str> for string inputs to avoid allocations when validation passes without modification.
- **R-STD-005** MUST: Validate range boundaries explicitly by calling .start() and .end() methods and checking against valid bounds before indexing or slicing operations.
- **R-STD-006** MUST: Implement std::fmt::Display for all validation error types to ensure consistent error formatting using the write! macro.
- **R-STD-007** MUST: Enforce Utf8Path usage through API design; accept only Utf8Path parameters in validation contexts.
- **R-STD-008** MUST: Use Result-based error handling; deny clippy::unwrap_used and clippy::expect_used in validation code paths.

### Verify

```bash
# Count public functions accepting Utf8Path
grep -r 'pub fn.*Utf8Path' crates/mdtest/src/ | grep -v 'test' | wc -l

# Verify backtrace capture in error types
grep -r 'std::backtrace::BacktraceStatus' crates/mdtest/src/ | wc -l

# Verify Cow usage for string validation
grep -r 'std::borrow::Cow' crates/mdtest/src/ | wc -l

# Enforce Result-based error handling
cargo clippy --package mdtest -- -D clippy::unwrap_used -D clippy::expect_used
```

**Accept when:**
- All public API functions accepting external input use Utf8Path, Cow, or Range types with explicit validation.
- Backtrace capture is present in error types for validation failures (grep finds BacktraceStatus usage).
- Clippy passes with unwrap_used and expect_used denied, forcing Result-based error handling.
- Range validation explicitly checks .start() and .end() methods against valid bounds.
- All validation error types implement std::fmt::Display with composed error messages.

<enforcement>
Clause Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review approval and CI pipeline success.
</enforcement>