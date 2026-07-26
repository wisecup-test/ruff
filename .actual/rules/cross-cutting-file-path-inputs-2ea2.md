# Adopt std Input Validation Pattern in Testing Infrastructure: File Path Inputs

These rules are ALWAYS ACTIVE for all markdown parsing, diagnostic processing, pattern matching, and test execution code in the mdtest testing infrastructure, particularly code that processes user-provided markdown files, embedded code blocks, and environment variables.

### Rules

- **R-FPI-001** MUST: All file path inputs MUST be validated using camino::Utf8Path to ensure valid UTF-8 encoding before filesystem operations.
- **R-FPI-002** MUST: All environment variable reads for test configuration MUST be wrapped in Result handling with validation before use.
- **R-FPI-003** MUST: All text range operations MUST be wrapped in functions that return Result<Range<usize>, ValidationError> and validate against source length.
- **R-FPI-004** MUST: All slice and collection indexing MUST use checked methods (.get()) or validated Range types instead of unchecked indexing.
- **R-FPI-005** SHOULD: Use validated newtypes that carry proof of validation in their type to allow inner functions to skip re-validation and prevent redundant validation in nested calls.
- **R-FPI-006** SHOULD: Document validation contracts in function signatures using doc comments and consider using newtype wrappers for validated data.
- **R-FPI-007** MAY: Add debug_assert! checks in performance-critical paths to verify validation contracts during development, provided upstream callers have pre-validated inputs (EXC-001).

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
- File path operations use camino::Utf8Path and validate existence before opening files
- Text range operations return Result and validate against source length
- Unit tests with malformed inputs verify panic-free error handling

<enforcement>
Clause Code MUST NOT skip or defer verification. All file path inputs, environment variables, and indexing operations must pass the verify commands before code is accepted. Violations trigger CI build failure and code review block.
</enforcement>