# Standardize Input Validation Using Rust Type System and Standard Library Primitives: File Paths Validated

These rules are ALWAYS ACTIVE for all markdown test file parsing, environment variable access, file path resolution, diagnostic range calculations, code block extraction, and directive parsing in the mdtest crate and related input processing paths.

### Rules

- **R-VALIDATION-001** MUST: File paths MUST be validated using camino::Utf8Path to ensure UTF-8 validity and prevent path traversal.
- **R-VALIDATION-002** MUST: All text offsets MUST be wrapped in ruff_source_file::OneIndexed and ranges in ruff_text_size::TextRange to prevent off-by-one errors.
- **R-VALIDATION-003** MUST: All environment variable access MUST include explicit error handling using .unwrap_or_default() or .ok() instead of bare .unwrap().
- **R-VALIDATION-004** MUST: All external input from markdown files, environment variables, and file system paths MUST be validated and sanitized before processing.
- **R-VALIDATION-005** SHOULD: Use std::borrow::Cow for input that may be borrowed or owned to avoid unnecessary allocations while maintaining safety.
- **R-VALIDATION-006** SHOULD: Implement serde::Deserialize for configuration structures to validate structured input at deserialization time.
- **R-VALIDATION-007** SHOULD: Log validation failures using tracing::error! with context about the invalid input for debugging.

### Verify

```bash
# Verify camino::Utf8Path usage for file paths
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Verify ruff_text_size::TextRange usage
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Verify std::borrow::Cow usage
grep -r 'use std::borrow::Cow' crates/mdtest/src/ | wc -l

# Verify environment variable access has error handling
grep -r 'std::env::var' crates/mdtest/src/ | grep -v 'unwrap()' | wc -l

# Run clippy with strict lints for unsafe indexing and unwrap usage
cargo clippy -- -D clippy::indexing_slicing -D clippy::unwrap_used
```

**Accept when:**
- All file path operations use camino::Utf8Path types
- All text range operations use ruff_text_size::TextRange or ruff_source_file::OneIndexed types
- All environment variable access includes explicit error handling (no bare .unwrap())
- Clippy passes with indexing_slicing and unwrap_used lints enabled
- No raw string slicing without prior bounds validation via Range types
- Validation failures are logged with context using tracing::error!

<enforcement>
Clause Code MUST NOT skip or defer verification. All external input processing paths must demonstrate type-safe validation using the specified primitives before merging. Security team must review violations in security-critical paths (file access, code execution).
</enforcement>