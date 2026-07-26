# Enforce std Library Input Validation for Internal API Boundaries: Validated Path Inputs

These rules are ALWAYS ACTIVE for all functions in mdtest crate modules (lib.rs, parser.rs, matcher.rs) that accept external input, including environment variable access, file path handling, diagnostic range processing, and code block parsing operations.

### Rules

- **R-VALIDATED-PATH-001** MUST: Validated path inputs MUST use camino::Utf8Path to enforce UTF-8 validity at type level.
- **R-VALIDATED-PATH-002** MUST: All public API functions accepting external input MUST use std::borrow::Cow, std::ops::Range, or camino::Utf8Path types with explicit validation.
- **R-VALIDATED-PATH-003** MUST: Backtrace capture MUST be present in error types for validation failures using std::backtrace::Backtrace::capture().
- **R-VALIDATED-PATH-004** MUST: All validation error types MUST implement std::fmt::Display for consistent error formatting.
- **R-VALIDATED-PATH-005** SHOULD: Use std::borrow::Cow<'_, str> for string inputs to avoid allocations when validation passes without modification.
- **R-VALIDATED-PATH-006** SHOULD: Validate range boundaries explicitly by calling .start() and .end() methods and checking against valid bounds before indexing or slicing operations.
- **R-VALIDATED-PATH-007** MUST: Result-based error handling MUST be used; unwrap and expect are prohibited in validation code paths.

### Verify

```bash
# Count public functions accepting Utf8Path
grep -r 'pub fn.*Utf8Path' crates/mdtest/src/ | grep -v 'test' | wc -l

# Check for backtrace status usage in error types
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
- No std::path::Path or String types are used at API boundaries for path validation

<enforcement>
Clause Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review approval. Violations trigger CI build failures and code review blocks until remediated.
</enforcement>