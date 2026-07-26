# Standardize std::backtrace and Range-Based Input Validation in Tracing Contexts: Modules Use Colored

These rules are ALWAYS ACTIVE for all code within the mdtest crate that performs diagnostic reporting, error handling, or trace point extraction from source ranges, including all modules within crates/mdtest/src/ that perform diagnostic reporting, functions that extract range.start() or range.end() from TextRange or diagnostic structures, error handling code that captures or formats std::backtrace::Backtrace, cache layer access patterns, and environment variable reads.

### Rules

- **R-BACKTRACE-001** MAY: Modules MAY use colored::Colorize for diagnostic output formatting but MUST ensure color codes do not interfere with range offset calculations.
- **R-BACKTRACE-002** MUST: All range.start() and range.end() calls in diagnostic reporting code MUST be preceded by bounds validation or wrapped in safe accessor functions.
- **R-BACKTRACE-003** MUST: All BacktraceStatus usage MUST include explicit handling for Captured, Disabled, and Unsupported states without panicking.
- **R-BACKTRACE-004** MUST: Cache layer get() calls MUST use Result/Option combinators (ok_or, unwrap_or, if let, match) rather than bare unwrap() or expect().
- **R-BACKTRACE-005** MUST: Environment variable access (MDTEST_TEST_FILTER, MDTEST_GITHUB_ANNOTATIONS_FORMAT) MUST be validated before processing using std::env::var().unwrap_or_else() with logged warnings for missing variables.
- **R-BACKTRACE-006** SHOULD: Create and reuse a validation helper function validate_range(range: TextRange, source_len: usize) -> Result<TextRange, ValidationError> across modules.

### Verify

```bash
# Detect unvalidated range.start() and range.end() calls
grep -rn 'range\.start()\|range\.end()' crates/mdtest/src/ | grep -v 'validate\|check\|is_valid' | wc -l | test $(cat) -eq 0

# Verify BacktraceStatus is explicitly handled
grep -rn 'BacktraceStatus' crates/mdtest/src/ | xargs grep -L 'match.*BacktraceStatus\|if.*status' | wc -l | test $(cat) -eq 0

# Verify cache layer get() calls use safe combinators
grep -rn '\.get(' crates/mdtest/src/ | grep -v 'ok_or\|unwrap_or\|match\|if let' | wc -l | test $(cat) -lt 5
```

**Accept when:**
- All range.start() and range.end() calls in crates/mdtest/src/ are preceded by bounds validation or wrapped in safe accessor functions
- All BacktraceStatus usage includes explicit handling for Captured, Disabled, and Unsupported states without panicking
- Cache layer get() calls use Result/Option combinators (ok_or, unwrap_or, if let, match) rather than bare unwrap() or expect()
- Environment variable reads include fallback values and logged warnings for missing variables
- Validation helper functions are documented in module-level comments for lib.rs, diagnostic.rs, parser.rs, and matcher.rs

<enforcement>
Clause Code MUST NOT skip or defer verification. CI pipeline MUST run grep-based verification commands to detect unvalidated range access patterns. Code review MUST include validation of range bounds and backtrace handling in diagnostic code. Clippy lints MUST be configured to warn on unwrap() and expect() usage in modules performing range extraction. Violations result in CI build failure and code review blocking merge.
</enforcement>