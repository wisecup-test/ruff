# Standardize std::backtrace and Range-Based Input Validation in Tracing Contexts: Error Reporting Functions

These rules are ALWAYS ACTIVE for all code within the mdtest crate that performs diagnostic reporting, error handling, or trace point extraction from source ranges, including all modules within crates/mdtest/src/ that perform diagnostic reporting, functions that extract range.start() or range.end() from TextRange, diagnostic_range, or backtick_offsets, error handling code that captures or formats std::backtrace::Backtrace, cache layer access patterns, and environment variable reads.

### Rules

- **R-BACKTRACE-001** MUST: Error reporting functions that use std::backtrace::BacktraceStatus MUST handle both Captured and Unsupported states without panicking.
- **R-BACKTRACE-002** MUST: All range.start() and range.end() calls in diagnostic reporting code MUST be preceded by bounds validation or wrapped in safe accessor functions.
- **R-BACKTRACE-003** MUST: All BacktraceStatus usage MUST include explicit handling for Captured, Disabled, and Unsupported states without panicking.
- **R-BACKTRACE-004** MUST: Cache layer get() calls MUST use Result/Option combinators (ok_or, unwrap_or, if let, match) rather than bare unwrap() or expect().
- **R-BACKTRACE-005** MUST: Environment variable access (MDTEST_TEST_FILTER, MDTEST_GITHUB_ANNOTATIONS_FORMAT) MUST be validated before processing using std::env::var().unwrap_or_else(|_| default_value) patterns with logged warnings for missing variables.
- **R-BACKTRACE-006** MAY: Performance-critical hot paths where range bounds have been proven valid by prior type-level guarantees (e.g., OneIndexed types from ruff_source_file) MAY be exempted from runtime validation via exception EXC-001.

### Verify

```bash
# Detect unvalidated range.start() and range.end() calls
grep -rn 'range\.start()\|range\.end()' crates/mdtest/src/ | grep -v 'validate\|check\|is_valid' | wc -l | test $(cat) -eq 0

# Detect BacktraceStatus usage without explicit handling
grep -rn 'BacktraceStatus' crates/mdtest/src/ | xargs grep -L 'match.*BacktraceStatus\|if.*status' | wc -l | test $(cat) -eq 0

# Detect cache layer get() calls without Result/Option combinators
grep -rn '\.get(' crates/mdtest/src/ | grep -v 'ok_or\|unwrap_or\|match\|if let' | wc -l | test $(cat) -lt 5
```

**Accept when:**
- All range.start() and range.end() calls in crates/mdtest/src/ are preceded by bounds validation or wrapped in safe accessor functions
- All BacktraceStatus usage includes explicit handling for Captured, Disabled, and Unsupported states without panicking
- Cache layer get() calls use Result/Option combinators (ok_or, unwrap_or, if let, match) rather than bare unwrap() or expect()
- Environment variable reads use std::env::var().unwrap_or_else() patterns with logged warnings for missing variables
- A validation helper function validate_range(range: TextRange, source_len: usize) -> Result<TextRange, ValidationError> exists for reuse across modules

<enforcement>
Claude Code MUST NOT skip or defer verification. All range access patterns, backtrace handling, and cache layer operations MUST be validated before code review approval. CI pipeline MUST run grep-based verification commands to detect unvalidated patterns. Code review MUST block merge if new diagnostic code lacks explicit validation. Runtime panics from range access MUST trigger incident review to add missing validation.
</enforcement>