# Standardize Input Validation Using Rust Type System and Standard Library Primitives: Environment Variable Access

These rules are ALWAYS ACTIVE for all environment variable access and external input processing in the mdtest crate and related modules handling untrusted markdown test files, file paths, and structured data.

### Rules

- **R-ENV-001** MUST: Environment variable access MUST use `std::env::var` with explicit error handling for missing or invalid values. Do not use bare `.unwrap()` on environment variable access.

### Verify

```bash
# Check for std::env::var usage with explicit error handling
grep -r 'std::env::var' crates/mdtest/src/ | grep -v 'unwrap()' | wc -l

# Verify no bare unwrap() on env::var calls
grep -r 'std::env::var.*unwrap()' crates/mdtest/src/ | wc -l

# Run clippy with unwrap_used lint enabled
cargo clippy -- -D clippy::unwrap_used

# Verify camino::Utf8Path usage for file paths
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Verify TextRange usage for text offsets
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Verify Cow usage for borrowed/owned input
grep -r 'use std::borrow::Cow' crates/mdtest/src/ | wc -l
```

**Accept when:**
- All environment variable access uses `std::env::var` with explicit error handling (`.unwrap_or_default()`, `.ok()`, or pattern matching)
- No bare `.unwrap()` calls on environment variable access results
- Clippy passes with `unwrap_used` lint enabled
- File path operations use `camino::Utf8Path` types
- Text range operations use `ruff_text_size::TextRange` or `ruff_source_file::OneIndexed` types
- All external input from markdown files, environment variables, and file system paths is validated at module boundaries
- Error handling for missing or invalid environment variables includes context about which variable failed and why

<enforcement>
Claude Code MUST NOT skip or defer verification. All environment variable access must be reviewed for explicit error handling before approving changes to mdtest crate input processing paths.
</enforcement>