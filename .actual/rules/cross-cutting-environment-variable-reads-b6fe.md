# Adopt std Input Validation Pattern in Testing Infrastructure: Environment Variable Reads

These rules are ALWAYS ACTIVE for all markdown parsing, diagnostic processing, pattern matching, and test execution code in the mdtest testing infrastructure, particularly for environment variable reads and file path operations on test files and snapshots.

### Rules

- **R-ENV-001** MUST: All environment variable reads (std::env::var) MUST be wrapped in Result handling and validated against expected formats before use.
- **R-ENV-002** MUST: All text range operations MUST be wrapped in functions that return Result<Range<usize>, ValidationError> and validate against source length.
- **R-ENV-003** MUST: All file path construction MUST use camino::Utf8Path::new() and validate existence before opening files.
- **R-ENV-004** MUST: All slice and collection indexing MUST use checked methods (.get()) or validated Range types instead of unchecked indexing.
- **R-ENV-005** SHOULD: Use validated newtypes that carry proof of validation in their type to allow inner functions to skip re-validation and prevent redundant validation in nested calls.
- **R-ENV-006** SHOULD: Add debug_assert! checks in performance-critical paths to verify validation contracts during development.
- **R-ENV-007** MAY: Defer validation to external dependencies (ruff_db, camino) for internal implementation details not exposed at public API boundaries, provided validation contracts are documented.

### Verify

```bash
# Check for unwrapped environment variable reads
grep -r 'std::env::var' crates/mdtest/src/ | grep -v 'Result' | wc -l | grep '^0$'

# Check for unchecked collection access
grep -r '\.get(' crates/mdtest/src/ | grep -v 'unwrap_or\|ok_or\|?' | wc -l

# Run clippy with strict indexing and unwrap lints
cargo clippy --all-targets -- -D clippy::indexing_slicing -D clippy::unwrap_used
```

**Accept when:**
- All environment variable reads are wrapped in Result handling with validation
- All slice and collection indexing uses checked methods (.get()) or validated Range types
- Clippy passes with indexing_slicing and unwrap_used lints enabled
- All file path operations use camino::Utf8Path and validate existence before use
- Text range operations return Result types with validation against source length
- Malformed input tests verify panic-free error handling

<enforcement>
Clause Code MUST NOT skip or defer verification. All environment variable reads and external inputs must be validated before use. Violations detected by clippy lints in CI must be remediated before merge. Code review must verify validation for all external inputs.
</enforcement>