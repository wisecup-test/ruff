# Standardize std::backtrace and Range-Based Input Validation in Tracing Contexts: Environment Variable Access

These rules are ALWAYS ACTIVE for all code within the mdtest crate that performs diagnostic reporting, error handling, or trace point extraction from source ranges, including modules that access environment variables, cache layers, or extract range boundaries from TextRange and diagnostic structures.

### Rules

- **R-BACKTRACE-001** SHOULD: Environment variable access via std::env::var SHOULD use Result handling with explicit error messages rather than expect() or unwrap().
- **R-BACKTRACE-002** SHOULD: Range extraction operations (range.start(), range.end(), token_range()) SHOULD be preceded by bounds validation or wrapped in safe accessor functions.
- **R-BACKTRACE-003** SHOULD: All std::backtrace::BacktraceStatus usage SHOULD include explicit handling for Captured, Disabled, and Unsupported states without panicking.
- **R-BACKTRACE-004** SHOULD: Cache layer get() calls on test_file.code_blocks, section.directives, or suite.files SHOULD use Result/Option combinators (ok_or, unwrap_or, if let, match) rather than bare unwrap() or expect().
- **R-BACKTRACE-005** MAY: Performance-critical hot paths where range bounds have been proven valid by prior type-level guarantees (e.g., OneIndexed types from ruff_source_file) MAY be exempted from runtime validation with documented safety rationale.

### Verify

```bash
# Detect unvalidated range.start() and range.end() calls
grep -rn 'range\.start()\|range\.end()' crates/mdtest/src/ | grep -v 'validate\|check\|is_valid' | wc -l | test $(cat) -eq 0

# Detect BacktraceStatus usage without explicit match/if handling
grep -rn 'BacktraceStatus' crates/mdtest/src/ | xargs grep -L 'match.*BacktraceStatus\|if.*status' | wc -l | test $(cat) -eq 0

# Detect bare get() calls without Result/Option combinators
grep -rn '\.get(' crates/mdtest/src/ | grep -v 'ok_or\|unwrap_or\|match\|if let' | wc -l | test $(cat) -lt 5
```

**Accept when:**
- All range.start() and range.end() calls in crates/mdtest/src/ are preceded by bounds validation or wrapped in safe accessor functions
- All BacktraceStatus usage includes explicit handling for Captured, Disabled, and Unsupported states without panicking
- Cache layer get() calls use Result/Option combinators (ok_or, unwrap_or, if let, match) rather than bare unwrap() or expect()
- Environment variable reads for MDTEST_TEST_FILTER and MDTEST_GITHUB_ANNOTATIONS_FORMAT use Result handling with explicit error messages

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline runs grep-based verification commands to detect unvalidated range access patterns. Code review blocks merge if new diagnostic code lacks explicit validation for range bounds or backtrace states. Violations trigger incident review to add missing validation.
</enforcement>