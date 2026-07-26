# Standardize Input Validation Using Rust Type System and Standard Library Primitives: Input Validation Occur

These rules are ALWAYS ACTIVE for all markdown test file parsing, environment variable access, file path resolution, diagnostic range calculations, code block extraction, and directive parsing in the mdtest crate.

### Rules

- **R-INPUT-001** SHOULD: Input validation SHOULD occur at module boundaries (parser.rs, diagnostic.rs, matcher.rs) before data flows to core processing logic.
- **R-INPUT-002** MUST: Use camino::Utf8Path for all file path handling instead of std::path::Path to enforce UTF-8 validity.
- **R-INPUT-003** MUST: Wrap all text offsets in ruff_source_file::OneIndexed and ranges in ruff_text_size::TextRange to prevent off-by-one errors.
- **R-INPUT-004** MUST: Access environment variables using std::env::var with explicit .unwrap_or_default() or .ok() to handle missing values (no bare .unwrap()).
- **R-INPUT-005** SHOULD: Use std::borrow::Cow for input that may be borrowed or owned, avoiding unnecessary allocations while maintaining safety.
- **R-INPUT-006** SHOULD: Implement serde::Deserialize for configuration structures to validate structured input at deserialization time.
- **R-INPUT-007** SHOULD: Log validation failures using tracing::error! with context about the invalid input for debugging.

### Verify

```bash
# Verify camino::Utf8Path usage for file paths
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Verify ruff_text_size::TextRange usage for ranges
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Verify std::borrow::Cow usage for borrowed/owned input
grep -r 'use std::borrow::Cow' crates/mdtest/src/ | wc -l

# Verify environment variable access has explicit error handling
grep -r 'std::env::var' crates/mdtest/src/ | grep -v 'unwrap()' | wc -l

# Run clippy with strict lints for unsafe indexing and unwrapping
cargo clippy -- -D clippy::indexing_slicing -D clippy::unwrap_used
```

**Accept when:**
- All file path operations use camino::Utf8Path types
- All text range operations use ruff_text_size::TextRange or ruff_source_file::OneIndexed types
- All environment variable access includes explicit error handling (no bare .unwrap())
- Clippy passes with indexing_slicing and unwrap_used lints enabled
- No raw string slicing without prior bounds validation via Range types
- Validation failures are logged with tracing::error! including context

<enforcement>
Clause Code MUST NOT skip or defer verification. All external input must be validated at module boundaries using type-safe primitives before processing. Violations in security-critical paths (file access, code execution) must be escalated to the security team.
</enforcement>