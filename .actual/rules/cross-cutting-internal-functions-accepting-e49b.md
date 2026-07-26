# Enforce std Library Input Validation for Internal API Boundaries: Internal Functions Accepting

These rules are ALWAYS ACTIVE for all internal API functions in the mdtest crate that accept external input from markdown files, environment variables, file paths, or user-provided content.

### Rules

- **R-STDLIB-VAL-001** MUST: All internal API functions accepting external input (file paths, environment variables, user content) MUST validate input using std library types (Cow, Range, Result) before processing.
- **R-STDLIB-VAL-002** MUST: Use std::borrow::Cow<'_, str> for string inputs to avoid allocations when validation passes without modification; clone only when normalization or sanitization is required.
- **R-STDLIB-VAL-003** MUST: Capture backtraces using std::backtrace::Backtrace::capture() in error types; check BacktraceStatus to determine if backtrace is available before formatting.
- **R-STDLIB-VAL-004** MUST: Validate range boundaries explicitly by calling .start() and .end() methods and checking against valid bounds before indexing or slicing operations.
- **R-STDLIB-VAL-005** MUST: Implement std::fmt::Display for all validation error types to ensure consistent error formatting; use write! macro to compose error messages with context.
- **R-STDLIB-VAL-006** MUST: Accept only camino::Utf8Path parameters for file path handling to enforce type-level validation at compile time.
- **R-STDLIB-VAL-007** SHOULD: Enforce Utf8Path usage through API design and add clippy::disallowed_types configuration to warn on Path usage in validation contexts.

### Verify

```bash
# Count public functions accepting Utf8Path
grep -r 'pub fn.*Utf8Path' crates/mdtest/src/ | grep -v 'test' | wc -l

# Verify backtrace capture usage
grep -r 'std::backtrace::BacktraceStatus' crates/mdtest/src/ | wc -l

# Verify Cow usage for string validation
grep -r 'std::borrow::Cow' crates/mdtest/src/ | wc -l

# Enforce Result-based error handling (deny unwrap/expect in validation paths)
cargo clippy --package mdtest -- -D clippy::unwrap_used -D clippy::expect_used
```

**Accept when:**
- All public API functions accepting external input use Utf8Path, Cow, or Range types with explicit validation
- Backtrace capture is present in error types for validation failures (grep finds BacktraceStatus usage)
- Clippy passes with unwrap_used and expect_used denied, forcing Result-based error handling
- All validation error types implement std::fmt::Display with context-rich error messages

<enforcement>
Claude Code MUST NOT skip or defer verification. All internal API functions accepting external input MUST be reviewed for std library validation patterns before approval. Violations block merge and trigger refactoring tickets.
</enforcement>