# Enforce Input Validation Using Rust Standard Library Types in Public API Surfaces: Public Functions That

These rules are ALWAYS ACTIVE for all public API functions in the mdtest crate that accept external input from markdown files, code blocks, file paths, diagnostic data, and environment variables.

### Rules

- **R-INPUT-001** MUST: All public API functions that accept external input MUST use Rust standard library types (std::ops::Range, std::borrow::Cow, std::fmt types) or validated domain types (camino::Utf8Path, ruff_text_size::TextRange, ruff_source_file::OneIndexed) to enforce type-level constraints rather than accepting raw String or &str for structured data.

- **R-INPUT-002** MUST: All file path parameters in public API functions MUST be wrapped in camino::Utf8Path at the API boundary to ensure UTF-8 validity and enable safe path manipulation.

- **R-INPUT-003** MUST: All text offset and range operations exposed through public interfaces MUST use ruff_text_size::TextRange and ruff_source_file::OneIndexed to prevent out-of-bounds access and off-by-one errors.

- **R-INPUT-004** MUST: Environment variable access in public API code paths MUST use explicit Result matching and validate content (e.g., parse as expected type) before use rather than using unwrap() or expect().

- **R-INPUT-005** MUST: Collection access in public API functions MUST use Option-returning methods (.get(), .iter()) rather than direct indexing to avoid panics on missing data.

- **R-INPUT-006** SHOULD: Prefer std::borrow::Cow<str> over String for input parameters to allow zero-copy validation when input is already owned.

### Verify

```bash
# Check for unvalidated string parameters in public APIs
grep -r 'pub fn.*(&str\|String)' crates/mdtest/src/*.rs | grep -v 'Utf8Path\|TextRange\|Cow' || echo 'No unvalidated string parameters in public APIs'

# Check that all env::var calls handle Result explicitly
grep -r 'env::var' crates/mdtest/src/*.rs | grep -v 'match\|unwrap_or\|ok()' || echo 'All env::var calls handle Result explicitly'

# Run clippy lints for unsafe indexing and unwrapping
cargo clippy -- -W clippy::indexing_slicing -W clippy::unwrap_used 2>&1 | grep -c 'crates/mdtest/src' || echo 'No unsafe indexing or unwrapping in mdtest'
```

**Accept when:**
- All public API functions accepting external input use validated types (Utf8Path, TextRange, OneIndexed, Cow) rather than raw String or &str
- Environment variable access uses explicit Result handling with validation before use
- Collection access in public APIs uses Option-returning methods (.get, .iter) rather than panicking operations (direct indexing)
- Clippy lints for indexing_slicing and unwrap_used produce no warnings in mdtest crate
- File path parameters are wrapped in camino::Utf8Path at public API boundaries
- Text offset operations use ruff_text_size::TextRange and ruff_source_file::OneIndexed types

<enforcement>
Claude Code MUST NOT skip or defer verification. All public API functions must be audited for compliance with R-INPUT-001 through R-INPUT-006. Violations in security-sensitive code paths require immediate remediation and security team review.
</enforcement>