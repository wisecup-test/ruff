# Enforce std Library Input Validation for Internal API Boundaries: Internal Use Std

These rules are ALWAYS ACTIVE for all internal API functions in the mdtest crate that accept external input from markdown files, environment variables, file paths, or diagnostic ranges.

### Rules

- **R-STDLIB-001** SHOULD: Internal APIs SHOULD use std::borrow::Cow for input parameters to avoid unnecessary allocations when validation passes.
- **R-STDLIB-002** MUST: All public API functions accepting external input MUST use Utf8Path, Cow, or Range types with explicit validation.
- **R-STDLIB-003** MUST: Backtrace capture MUST be present in error types for validation failures using std::backtrace::Backtrace::capture().
- **R-STDLIB-004** MUST: All validation error types MUST implement std::fmt::Display for consistent error formatting.
- **R-STDLIB-005** MUST: Range boundaries MUST be validated explicitly by calling .start() and .end() methods and checking against valid bounds before indexing or slicing operations.
- **R-STDLIB-006** MUST: Unwrap and expect usage MUST NOT appear in validation code paths; Result-based error handling is required.

### Verify

```bash
# Count public functions accepting Utf8Path
grep -r 'pub fn.*Utf8Path' crates/mdtest/src/ | grep -v 'test' | wc -l

# Verify backtrace capture usage
grep -r 'std::backtrace::BacktraceStatus' crates/mdtest/src/ | wc -l

# Verify Cow usage for string inputs
grep -r 'std::borrow::Cow' crates/mdtest/src/ | wc -l

# Enforce Result-based error handling
cargo clippy --package mdtest -- -D clippy::unwrap_used -D clippy::expect_used
```

**Accept when:**
- All public API functions accepting external input use Utf8Path, Cow, or Range types with explicit validation
- Backtrace capture is present in error types for validation failures (grep finds BacktraceStatus usage)
- Clippy passes with unwrap_used and expect_used denied, forcing Result-based error handling
- All validation error types implement std::fmt::Display
- Range boundary validation is explicit with .start() and .end() method calls

<enforcement>
Clause Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review approval and CI pipeline success.
</enforcement>