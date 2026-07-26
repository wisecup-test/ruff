# Adopt std Input Validation Pattern in Testing Infrastructure: Text Range Inputs

These rules are ALWAYS ACTIVE for all markdown parsing, diagnostic processing, pattern matching, and test execution code in the mdtest testing infrastructure that processes user-provided markdown files and embedded code blocks.

### Rules

- **R-TXTRANGE-001** MUST: All text range inputs (TextRange, Range<usize>) MUST be validated using std::ops::Range and bounds-checked against source file length before dereferencing.
- **R-TXTRANGE-002** MUST: All environment variable reads (MDTEST_TEST_FILTER, MDTEST_GITHUB_ANNOTATIONS_FORMAT) MUST be wrapped in Result handling with validation before use.
- **R-TXTRANGE-003** MUST: All slice and collection indexing MUST use checked methods (.get()) or validated Range types instead of unchecked indexing.
- **R-TXTRANGE-004** MUST: All file path operations on test files and snapshots MUST use camino::Utf8Path::new() and validate existence before opening files.
- **R-TXTRANGE-005** SHOULD: Wrap text range operations in functions that return Result<Range<usize>, ValidationError> and validate against source length.
- **R-TXTRANGE-006** SHOULD: Use validated newtypes that carry proof of validation in their type to allow inner functions to skip re-validation in performance-critical paths.
- **R-TXTRANGE-007** MAY: Add debug_assert! checks in performance-critical paths to verify validation contracts during development (EXC-001: Performance-critical hot paths where inputs are pre-validated by upstream callers).

### Verify

```bash
# Verify no environment variable reads bypass Result handling
grep -r 'std::env::var' crates/mdtest/src/ | grep -v 'Result' | wc -l | grep '^0$'

# Verify all collection indexing uses checked methods
grep -r '\.get(' crates/mdtest/src/ | grep -v 'unwrap_or\|ok_or\|?' | wc -l

# Run clippy with strict indexing and unwrap lints
cargo clippy --all-targets -- -D clippy::indexing_slicing -D clippy::unwrap_used
```

**Accept when:**
- All environment variable reads are wrapped in Result handling with validation
- All slice/collection indexing uses checked methods (.get()) or validated Range types
- Clippy passes with indexing_slicing and unwrap_used lints enabled
- All text range operations validate bounds against source file length before use
- All file path operations use camino::Utf8Path and validate existence
- Unit tests with malformed inputs verify panic-free error handling

<enforcement>
Clause Code MUST NOT skip or defer verification. All text range inputs, environment variables, and file path operations MUST be validated before use. Violations detected by clippy lints in CI pipeline MUST block merge. Code review MUST verify validation for all external inputs before approval.
</enforcement>