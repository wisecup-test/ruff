# Standardize Input Validation Using Rust Type System and Standard Library Primitives: Validation Errors Propagated

These rules are ALWAYS ACTIVE for all markdown test file parsing, environment variable access, file path resolution, diagnostic range calculations, code block extraction, and directive parsing in the mdtest crate and related input processing paths.

### Rules

- **R-VAL-001** SHOULD: Validation errors SHOULD be propagated using Result types and logged via tracing::error! for observability.

### Verify

```bash
# Verify type-safe validation primitives are in use
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l
grep -r 'use std::borrow::Cow' crates/mdtest/src/ | wc -l

# Verify environment variable access includes error handling
grep -r 'std::env::var' crates/mdtest/src/ | grep -v 'unwrap()' | wc -l

# Verify clippy lints pass for unsafe patterns
cargo clippy -- -D clippy::indexing_slicing -D clippy::unwrap_used
```

**Accept when:**
- All file path operations use camino::Utf8Path types
- All text range operations use ruff_text_size::TextRange or ruff_source_file::OneIndexed types
- All environment variable access includes explicit error handling (no bare .unwrap())
- Clippy passes with indexing_slicing and unwrap_used lints enabled
- No raw string slicing without prior bounds validation via Range types
- Validation failures are logged using tracing::error! with context about invalid input

<enforcement>
Clause R-VAL-001 verification is mandatory. Claude Code MUST NOT skip or defer verification of Result type propagation and tracing::error! logging for all external input validation paths.
</enforcement>