# Standardize Input Validation Using Rust Type System and Standard Library Primitives: External Input Validated

These rules are ALWAYS ACTIVE for all external input processing in the mdtest crate, including markdown file parsing, environment variable access, file path resolution, diagnostic range calculations, code block extraction, and directive parsing.

### Rules

- **R-INPUT-001** MUST: All external input MUST be validated using Rust's type system primitives (std::borrow::Cow, std::ops::Range, std::ops::Deref) before processing.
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
- Clippy passes with indexpy::indexing_slicing and clippy::unwrap_used lints enabled
- No raw string slicing without prior bounds validation via Range types
- Validation failures are logged with context using tracing::error!

<enforcement>
Clause Code MUST NOT skip or defer verification. All external input processing MUST pass clippy lints and type-safety checks before merge. Security team MUST review violations in security-critical paths (file access, code execution). Exceptions require documented performance benchmarks or technical justification with EXC-001 reference.
</enforcement>