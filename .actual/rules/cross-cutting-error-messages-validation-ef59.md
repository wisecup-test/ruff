# Enforce std Library Input Validation for Internal API Boundaries: Error Messages Validation

These rules are ALWAYS ACTIVE for all functions in mdtest crate modules (lib.rs, parser.rs, matcher.rs) that accept external input from markdown files, environment variables, file paths, and diagnostic ranges.

### Rules

- **R-VALIDATION-001** MUST: Error messages from validation failures MUST implement std::fmt::Display for consistent formatting across module boundaries.

### Verify

```bash
# Check for Utf8Path usage in public APIs
grep -r 'pub fn.*Utf8Path' crates/mdtest/src/ | grep -v 'test' | wc -l

# Check for backtrace capture in error types
grep -r 'std::backtrace::BacktraceStatus' crates/mdtest/src/ | wc -l

# Check for Cow usage in string validation
grep -r 'std::borrow::Cow' crates/mdtest/src/ | wc -l

# Enforce Result-based error handling
cargo clippy --package mdtest -- -D clippy::unwrap_used -D clippy::expect_used
```

**Accept when:**
- All public API functions accepting external input use Utf8Path, Cow, or Range types with explicit validation
- Backtrace capture is present in error types for validation failures (grep finds BacktraceStatus usage)
- Clippy passes with unwrap_used and expect_used denied, forcing Result-based error handling
- All validation error types implement std::fmt::Display

<enforcement>
Clause Code MUST NOT skip or defer verification. All validation error types must implement std::fmt::Display. Violations trigger CI build failure and code review blocks.
</enforcement>