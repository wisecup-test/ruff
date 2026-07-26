# Adopt std Input Validation Pattern in Testing Infrastructure: Borrowed Data Use

These rules are ALWAYS ACTIVE for all markdown parsing, diagnostic processing, pattern matching, and test execution code in the mdtest testing infrastructure, particularly code that processes user-provided markdown files, embedded code blocks, and environment variables.

### Rules

- **R-BORROW-001** SHOULD: Borrowed data SHOULD use std::borrow::Cow to minimize allocations while maintaining safety guarantees.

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
- Text range operations return Result<Range<usize>, ValidationError> and validate against source length
- File paths use camino::Utf8Path::new() and validate existence before opening
- Validated environment variable reader functions return Result and validate format/content
- Debug assertions verify validation contracts in performance-critical paths
- Validation contracts are documented in function signatures and doc comments

<enforcement>
Clause Code MUST NOT skip or defer verification. All external inputs (markdown content, environment variables, file paths, diagnostic data) MUST be validated using std library primitives or type-safe wrappers before processing. Violations detected by clippy lints or code review MUST block merge.
</enforcement>