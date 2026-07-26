# Adopt std Input Validation Pattern in Testing Infrastructure: Static Validation Data

These rules are ALWAYS ACTIVE for all markdown parsing, diagnostic processing, pattern matching, and test execution code in the mdtest testing infrastructure, particularly code that processes user-provided markdown files, embedded code blocks, and environment variables.

### Rules

- **R-STDVAL-001** MAY: Static validation data MAY be stored in std::sync::LazyLock for thread-safe lazy initialization.
- **R-STDVAL-002** MUST: All text range operations MUST be wrapped in functions that return Result<Range<usize>, ValidationError> and validate against source length.
- **R-STDVAL-003** MUST: All file path construction MUST use camino::Utf8Path::new() and validate existence before opening files.
- **R-STDVAL-004** MUST: All environment variable reads MUST be wrapped in Result handling with validation of format and content.
- **R-STDVAL-005** MUST: All slice and collection indexing MUST use checked methods (.get()) or validated Range types, never unchecked indexing.
- **R-STDVAL-006** SHOULD: Performance-critical hot paths with pre-validated upstream inputs MAY defer re-validation with documented validation contracts.
- **R-STDVAL-007** SHOULD: Use validated newtypes that carry proof of validation in their type to allow inner functions to skip re-validation.
- **R-STDVAL-008** SHOULD: Add debug_assert! checks in performance-critical paths to verify validation contracts during development.

### Verify

```bash
# Verify all environment variable reads are wrapped in Result handling
grep -r 'std::env::var' crates/mdtest/src/ | grep -v 'Result' | wc -l | grep '^0$'

# Verify all slice/collection indexing uses checked methods
grep -r '\.get(' crates/mdtest/src/ | grep -v 'unwrap_or\|ok_or\|?' | wc -l

# Run clippy with strict indexing and unwrap lints
cargo clippy --all-targets -- -D clippy::indexing_slicing -D clippy::unwrap_used
```

**Accept when:**
- All environment variable reads are wrapped in Result handling with validation
- All slice/collection indexing uses checked methods (.get()) or validated Range types
- Clippy passes with indexing_slicing and unwrap_used lints enabled
- All text range operations validate against source length before use
- All file path operations use camino::Utf8Path and validate existence
- Unit tests with malformed inputs verify panic-free error handling

<enforcement>
Clause Code MUST NOT skip or defer verification. All rules in this file are mandatory for code in scope. Violations detected by Clippy lints in CI must be remediated before merge. Code review must verify validation for all external inputs (markdown content, environment variables, file paths) before approval.
</enforcement>