# Standardize Input Validation Using Rust Type System and Standard Library Primitives: Parsed Structures Use

These rules are ALWAYS ACTIVE for all files in the mdtest crate that process external input from markdown files, environment variables, file system paths, and structured data requiring parsing and validation before execution.

### Rules

- **R-PARSED-001** SHOULD: Parsed structures SHOULD use serde::Deserialize with explicit type constraints to validate structured input.

### Verify

```bash
# Verify camino::Utf8Path usage for file paths
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Verify ruff_text_size::TextRange usage for text ranges
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Verify std::borrow::Cow usage for borrowed/owned input
grep -r 'use std::borrow::Cow' crates/mdtest/src/ | wc -l

# Verify environment variable access includes error handling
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
- serde::Deserialize is implemented for all configuration structures with explicit type constraints

<enforcement>
Clause Code MUST NOT skip or defer verification. All external input processing paths must demonstrate type-safe validation using Rust's type system and standard library primitives before merge.
</enforcement>