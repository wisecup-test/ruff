# Standardize Input Validation Using Rust Type System and Standard Library Primitives: Text Ranges Offsets

These rules are ALWAYS ACTIVE for all markdown test file parsing, environment variable access, file path resolution, diagnostic range calculations, code block extraction, and directive parsing in the mdtest crate.

### Rules

- **R-TEXTRANGE-001** MUST: Text ranges and offsets MUST use domain-specific types (ruff_text_size::TextRange, ruff_source_file::OneIndexed) rather than raw integers.
- **R-TEXTRANGE-002** MUST: All file path operations MUST use camino::Utf8Path types instead of std::path::Path to enforce UTF-8 validity.
- **R-TEXTRANGE-003** MUST: All environment variable access MUST include explicit error handling (no bare .unwrap()) using .unwrap_or_default() or .ok().
- **R-TEXTRANGE-004** MUST: No raw string slicing without prior bounds validation via Range types.
- **R-TEXTRANGE-005** SHOULD: Use std::borrow::Cow for input that may be borrowed or owned to avoid unnecessary allocations while maintaining safety.
- **R-TEXTRANGE-006** SHOULD: Log validation failures using tracing::error! with context about the invalid input for debugging.

### Verify

```bash
# Verify camino::Utf8Path usage for file paths
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Verify ruff_text_size::TextRange usage for text ranges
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

<enforcement>
Claude Code MUST NOT skip or defer verification. All external input processing in the mdtest crate MUST conform to these type-safe validation rules before code review approval.
</enforcement>