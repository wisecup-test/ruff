# Standardize Input Validation Using Rust Type System and Standard Library Primitives: Raw String Slicing

These rules are ALWAYS ACTIVE for all markdown test file parsing, environment variable access, file path resolution, diagnostic range calculations, code block extraction, and directive parsing in the mdtest crate and related input processing paths.

### Rules

- **R-VALIDATION-001** MUST_NOT: Raw string slicing or indexing MUST_NOT be used without prior bounds checking via Range or TextRange types.

### Verify

```bash
# Verify type-safe path handling
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Verify type-safe range handling
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Verify Cow usage for borrowed/owned input
grep -r 'use std::borrow::Cow' crates/mdtest/src/ | wc -l

# Verify environment variable error handling
grep -r 'std::env::var' crates/mdtest/src/ | grep -v 'unwrap()' | wc -l

# Run clippy with strict indexing and unwrap lints
cargo clippy -- -D clippy::indexing_slicing -D clippy::unwrap_used
```

**Accept when:**
- All file path operations use camino::Utf8Path types
- All text range operations use ruff_text_size::TextRange or ruff_source_file::OneIndexed types
- All environment variable access includes explicit error handling (no bare .unwrap())
- Clippy passes with indexing_slicing and unwrap_used lints enabled
- No raw string slicing without prior bounds validation via Range types

<enforcement>
Clause R-VALIDATION-001 is verified by Clippy lints in CI pipeline (clippy::indexing_slicing, clippy::unwrap_used), code review checklist requiring type-safe validation for all external input, and automated grep checks verifying presence of validation types. Claude Code MUST NOT skip or defer verification of this rule.
</enforcement>