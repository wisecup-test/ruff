# Standardize std::backtrace and Range-Based Input Validation in Tracing Contexts: Diagnostic Formatting That

These rules are ALWAYS ACTIVE for all code within the mdtest crate that performs diagnostic reporting, error handling, or trace point extraction from source ranges, including all modules within crates/mdtest/src/ that perform diagnostic reporting, functions that extract range.start() or range.end() from TextRange, diagnostic_range, or backtick_offsets, error handling code that captures or formats std::backtrace::Backtrace, cache layer access patterns using get() on test_file.code_blocks, section.directives, or suite.files, and environment variable reads for MDTEST_TEST_FILTER and MDTEST_GITHUB_ANNOTATIONS_FORMAT.

### Rules

- **R-BACKTRACE-001** MUST: Diagnostic formatting that uses std::fmt::Display or std::fmt::Write MUST validate input strings for valid UTF-8 sequences before writing.
- **R-BACKTRACE-002** MUST: All range.start() and range.end() calls in diagnostic reporting code MUST be preceded by bounds validation or wrapped in safe accessor functions that verify the range is within source file boundaries.
- **R-BACKTRACE-003** MUST: All BacktraceStatus usage MUST include explicit handling for Captured, Disabled, and Unsupported states without panicking, using match expressions with fallback error messages.
- **R-BACKTRACE-004** MUST: Cache layer get() calls MUST use Result/Option combinators (ok_or, unwrap_or, if let, match) rather than bare unwrap() or expect() calls.
- **R-BACKTRACE-005** MUST: Environment variable access for MDTEST_TEST_FILTER and MDTEST_GITHUB_ANNOTATIONS_FORMAT MUST use std::env::var().unwrap_or_else(|_| default_value) patterns with logged warnings for missing variables.
- **R-BACKTRACE-006** MAY: Performance-critical hot paths where range bounds have been proven valid by prior type-level guarantees (e.g., OneIndexed types from ruff_source_file) MAY be exempted from runtime validation with documented safety rationale and maintainer approval.

### Verify

```bash
# Detect unvalidated range.start() and range.end() calls
grep -rn 'range\.start()\|range\.end()' crates/mdtest/src/ | grep -v 'validate\|check\|is_valid' | wc -l | test $(cat) -eq 0

# Detect BacktraceStatus usage without explicit handling
grep -rn 'BacktraceStatus' crates/mdtest/src/ | xargs grep -L 'match.*BacktraceStatus\|if.*status' | wc -l | test $(cat) -eq 0

# Detect unsafe cache layer get() calls
grep -rn '\.get(' crates/mdtest/src/ | grep -v 'ok_or\|unwrap_or\|match\|if let' | wc -l | test $(cat) -lt 5
```

**Accept when:**
- All range.start() and range.end() calls in crates/mdtest/src/ are preceded by bounds validation or wrapped in safe accessor functions
- All BacktraceStatus usage includes explicit handling for Captured, Disabled, and Unsupported states without panicking
- Cache layer get() calls use Result/Option combinators (ok_or, unwrap_or, if let, match) rather than bare unwrap() or expect()
- All diagnostic formatting code validates input strings for valid UTF-8 sequences before writing
- Environment variable reads use unwrap_or_else patterns with logged warnings for missing variables

<enforcement>
Claude Code MUST NOT skip or defer verification. All range access patterns, backtrace handling, and cache layer operations MUST be validated before code review approval. CI pipeline MUST run verification commands and fail the build if unvalidated range access patterns are detected above threshold.
</enforcement>