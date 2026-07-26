# Standardize std::backtrace and Range-Based Input Validation in Tracing Contexts: Modules That Extract

These rules are ALWAYS ACTIVE for all code within the mdtest crate that performs diagnostic reporting, error handling, or trace point extraction from source ranges, including modules that extract trace points via range.start() or range.end(), error handling code that captures or formats std::backtrace::Backtrace, cache layer access patterns, and environment variable reads.

### Rules

- **R-BACKTRACE-001** MUST: All modules that extract trace points via range.start() or range.end() MUST validate that the range is within the bounds of the source text before dereferencing.
- **R-BACKTRACE-002** MUST: All BacktraceStatus usage MUST include explicit handling for Captured, Disabled, and Unsupported states without panicking.
- **R-BACKTRACE-003** MUST: Cache layer get() calls MUST use Result/Option combinators (ok_or, unwrap_or, if let, match) rather than bare unwrap() or expect().
- **R-BACKTRACE-004** SHOULD: Create a validation helper function validate_range(range: TextRange, source_len: usize) -> Result<TextRange, ValidationError> for reuse across modules.
- **R-BACKTRACE-005** SHOULD: Wrap cache layer get() calls with ok_or_else() or unwrap_or_default() patterns that provide context-specific error messages.
- **R-BACKTRACE-006** SHOULD: For environment variable access, use std::env::var().unwrap_or_else(|_| default_value) with logged warnings for missing variables.

### Verify

```bash
# Detect unvalidated range.start() and range.end() calls
grep -rn 'range\.start()\|range\.end()' crates/mdtest/src/ | grep -v 'validate\|check\|is_valid' | wc -l | test $(cat) -eq 0

# Verify all BacktraceStatus usage includes explicit handling
grep -rn 'BacktraceStatus' crates/mdtest/src/ | xargs grep -L 'match.*BacktraceStatus\|if.*status' | wc -l | test $(cat) -eq 0

# Verify cache layer get() calls use safe combinators
grep -rn '\.get(' crates/mdtest/src/ | grep -v 'ok_or\|unwrap_or\|match\|if let' | wc -l | test $(cat) -lt 5
```

**Accept when:**
- All range.start() and range.end() calls in crates/mdtest/src/ are preceded by bounds validation or wrapped in safe accessor functions
- All BacktraceStatus usage includes explicit handling for Captured, Disabled, and Unsupported states without panicking
- Cache layer get() calls use Result/Option combinators (ok_or, unwrap_or, if let, match) rather than bare unwrap() or expect()
- Environment variable reads for MDTEST_TEST_FILTER and MDTEST_GITHUB_ANNOTATIONS_FORMAT use unwrap_or_else() with logged warnings for missing variables
- Module-level comments in lib.rs, diagnostic.rs, parser.rs, and matcher.rs document the validation contract

<enforcement>
Claude Code MUST NOT skip or defer verification. All range access patterns, backtrace handling, and cache layer operations MUST be validated before merging. CI build fails if verification commands detect unvalidated range access patterns above threshold. Code review blocks merge if new diagnostic code lacks explicit validation for range bounds or backtrace states.
</enforcement>