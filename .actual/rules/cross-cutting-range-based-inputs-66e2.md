# Enforce std Library Input Validation for Internal API Boundaries: Range Based Inputs

These rules are ALWAYS ACTIVE for all functions in mdtest crate modules (lib.rs, parser.rs, matcher.rs) that accept external input, including environment variable access, file path handling, diagnostic range processing, and code block parsing operations.

### Rules

- **R-STDLIB-VAL-001** SHOULD: Range-based inputs (diagnostic ranges, token offsets) SHOULD be validated using std::ops::Range with explicit start() boundary checks before indexing or slicing operations.

### Verify

```bash
# Check for Utf8Path usage in public APIs accepting external input
grep -r 'pub fn.*Utf8Path' crates/mdtest/src/ | grep -v 'test' | wc -l

# Check for backtrace capture in error types
grep -r 'std::backtrace::BacktraceStatus' crates/mdtest/src/ | wc -l

# Check for Cow usage in string validation
grep -r 'std::borrow::Cow' crates/mdtest/src/ | wc -l

# Enforce Result-based error handling (no unwrap/expect in validation paths)
cargo clippy --package mdtest -- -D clippy::unwrap_used -D clippy::expect_used
```

**Accept when:**
- All public API functions accepting external input use Utf8Path, Cow, or Range types with explicit validation
- Backtrace capture is present in error types for validation failures (grep finds BacktraceStatus usage)
- Clippy passes with unwrap_used and expect_used denied, forcing Result-based error handling
- Range boundary checks explicitly call .start() and .end() methods before indexing or slicing
- std::fmt::Display is implemented for all validation error types

<enforcement>
Clause Code MUST NOT skip or defer verification. All range-based inputs must be validated at internal API boundaries using std library types before processing untrusted external data.
</enforcement>