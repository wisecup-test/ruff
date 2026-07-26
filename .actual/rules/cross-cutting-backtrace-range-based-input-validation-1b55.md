# Standardize std::backtrace and Range-Based Input Validation in Tracing Contexts: Cache Layer Operations

These rules are ALWAYS ACTIVE for all code within the mdtest crate that performs diagnostic reporting, error handling, or trace point extraction from source ranges, including all modules within crates/mdtest/src/ that extract range.start() or range.end() from TextRange, diagnostic_range, or backtick_offsets, perform error handling with std::backtrace::Backtrace, or access cache layer operations using get() on test_file.code_blocks, section.directives, or suite.files.

### Rules

- **R-CACHE-001** SHOULD: Cache layer operations (get() calls on code_blocks, directives, files) SHOULD validate returned Option values before unwrapping or indexing.
- **R-RANGE-001** SHOULD: Range extraction operations (range.start(), range.end(), token_range()) SHOULD be preceded by bounds validation or wrapped in safe accessor functions to prevent out-of-bounds panics.
- **R-BACKTRACE-001** SHOULD: std::backtrace::BacktraceStatus handling SHOULD use explicit match expressions to handle Captured, Disabled, and Unsupported variants with fallback error messages rather than assuming capture success.
- **R-ENV-001** SHOULD: Environment variable reads (MDTEST_TEST_FILTER, MDTEST_GITHUB_ANNOTATIONS_FORMAT) SHOULD use std::env::var().unwrap_or_else(|_| default_value) patterns with logged warnings for missing variables.
- **R-UNWRAP-001** SHOULD: Cache layer get() calls SHOULD use Result/Option combinators (ok_or, unwrap_or, if let, match) rather than bare unwrap() or expect().

### Verify

```bash
# Detect unvalidated range.start() and range.end() calls
grep -rn 'range\.start()\|range\.end()' crates/mdtest/src/ | grep -v 'validate\|check\|is_valid' | wc -l | test $(cat) -eq 0

# Detect BacktraceStatus usage without explicit handling
grep -rn 'BacktraceStatus' crates/mdtest/src/ | xargs grep -L 'match.*BacktraceStatus\|if.*status' | wc -l | test $(cat) -eq 0

# Detect unvalidated cache layer get() calls
grep -rn '\.get(' crates/mdtest/src/ | grep -v 'ok_or\|unwrap_or\|match\|if let' | wc -l | test $(cat) -lt 5
```

**Accept when:**
- All range.start() and range.end() calls in crates/mdtest/src/ are preceded by bounds validation or wrapped in safe accessor functions
- All BacktraceStatus usage includes explicit handling for Captured, Disabled, and Unsupported states without panicking
- Cache layer get() calls use Result/Option combinators (ok_or, unwrap_or, if let, match) rather than bare unwrap() or expect()
- Environment variable access uses unwrap_or_else() patterns with logged warnings for missing variables
- No unvalidated range access patterns are detected above the defined threshold

<enforcement>
Claude Code MUST NOT skip or defer verification. All three bash verification commands MUST pass before accepting code changes. Code review MUST include validation of range bounds and backtrace handling in diagnostic code. Clippy lints configured to warn on unwrap() and expect() usage in modules performing range extraction MUST be enforced.
</enforcement>