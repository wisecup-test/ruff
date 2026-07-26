# Adopt std Input Validation Pattern in Testing Infrastructure: String Formatting Operations

These rules are ALWAYS ACTIVE for all markdown parsing, diagnostic processing, pattern matching, and test execution code in the mdtest testing infrastructure, particularly code that processes user-provided markdown files, embedded code blocks, and environment variables.

### Rules

- **R-STDVAL-001** SHOULD: String formatting operations SHOULD use std::fmt::Display and std::fmt::Write traits to ensure type-safe output generation.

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
- String formatting operations consistently use std::fmt::Display and std::fmt::Write traits
- Text range operations return Result<Range<usize>, ValidationError> and validate against source length
- File path operations use camino::Utf8Path::new() with existence validation
- Environment variable reader functions return Result and validate format/content
- Debug assertions verify validation contracts in performance-critical paths

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code in scope. Violations detected by clippy lints or code review must be remediated before merge.
</enforcement>