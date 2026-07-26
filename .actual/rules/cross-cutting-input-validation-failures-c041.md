# Enforce std Library Input Validation for Internal API Boundaries: Input Validation Failures

These rules are ALWAYS ACTIVE for all functions in mdtest crate modules (lib.rs, parser.rs, matcher.rs) that accept external input from markdown files, environment variables, file paths, and diagnostic ranges.

### Rules

- **R-VALIDATION-001** MUST: Input validation failures MUST capture backtrace information using std::backtrace::BacktraceStatus for diagnostic purposes.
- **R-VALIDATION-002** MUST: All public API functions accepting external input MUST use std::borrow::Cow, camino::Utf8Path, or std::ops::Range types with explicit validation.
- **R-VALIDATION-003** MUST: All validation error types MUST implement std::fmt::Display for consistent error formatting using the write! macro.
- **R-VALIDATION-004** MUST: Range boundaries MUST be validated explicitly by calling .start() and .end() methods and checking against valid bounds before indexing or slicing operations.
- **R-VALIDATION-005** SHOULD: Use std::borrow::Cow<'_, str> for string inputs to avoid allocations when validation passes without modification; clone only when normalization or sanitization is required.
- **R-VALIDATION-006** SHOULD: Capture backtraces using std::backtrace::Backtrace::capture() in error types; check BacktraceStatus to determine if backtrace is available before formatting.

### Verify

```bash
# Count public functions accepting Utf8Path
grep -r 'pub fn.*Utf8Path' crates/mdtest/src/ | grep -v 'test' | wc -l

# Check for backtrace status usage in validation
grep -r 'std::backtrace::BacktraceStatus' crates/mdtest/src/ | wc -l

# Check for Cow usage in validation contexts
grep -r 'std::borrow::Cow' crates/mdtest/src/ | wc -l

# Enforce Result-based error handling
cargo clippy --package mdtest -- -D clippy::unwrap_used -D clippy::expect_used
```

**Accept when:**
- All public API functions accepting external input use Utf8Path, Cow, or Range types with explicit validation
- Backtrace capture is present in error types for validation failures (grep finds BacktraceStatus usage)
- Clippy passes with unwrap_used and expect_used denied, forcing Result-based error handling
- All validation error types implement std::fmt::Display
- Range boundary validation is explicit before indexing or slicing operations

<enforcement>
Clause Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review approval and CI pipeline success.
</enforcement>