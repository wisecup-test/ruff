# Enforce Input Validation Using Rust Standard Library Types in Public API Surfaces: Public Functions Not

These rules are ALWAYS ACTIVE for all public API functions in lib.rs, diagnostic.rs, parser.rs, and matcher.rs that accept external input from markdown files, code blocks, file paths, and environment variables.

### Rules

- **R-VALIDATE-001** MUST NOT: Public API functions MUST NOT accept raw String or &str for structured data (paths, ranges, offsets) without wrapping in validated types (camino::Utf8Path, ruff_text_size::TextRange, ruff_source_file::OneIndexed, or std::borrow::Cow).
- **R-VALIDATE-002** MUST: All file path parameters in public API functions MUST be wrapped in camino::Utf8Path to ensure UTF-8 validity and enable safe path manipulation.
- **R-VALIDATE-003** MUST: All text offset and range operations exposed through public interfaces MUST use ruff_text_size::TextRange and ruff_source_file::OneIndexed to prevent out-of-bounds access and off-by-one errors.
- **R-VALIDATE-004** MUST: Environment variable access in public code paths MUST use explicit Result matching and validate content before use; MUST NOT use unwrap() or expect() without validation.
- **R-VALIDATE-005** MUST: Collection access in public APIs MUST use Option-returning methods (.get(), .iter()) rather than indexing operations to avoid panics on invalid input.
- **R-VALIDATE-006** SHOULD: Prefer std::borrow::Cow<str> over String for input parameters to allow zero-copy validation when input is already owned.

### Verify

```bash
# Check for unvalidated string parameters in public APIs
grep -r 'pub fn.*(&str\|String)' crates/mdtest/src/*.rs | grep -v 'Utf8Path\|TextRange\|Cow' || echo 'No unvalidated string parameters in public APIs'

# Check environment variable handling uses explicit Result matching
grep -r 'env::var' crates/mdtest/src/*.rs | grep -v 'match\|unwrap_or\|ok()' || echo 'All env::var calls handle Result explicitly'

# Check for unsafe indexing and unwrapping in mdtest
cargo clippy -- -W clippy::indexing_slicing -W clippy::unwrap_used 2>&1 | grep -c 'crates/mdtest/src' || echo 'No unsafe indexing or unwrapping in mdtest'
```

**Accept when:**
- All public API functions accepting external input use validated types (Utf8Path, TextRange, OneIndexed, Cow) rather than raw String or &str
- Environment variable access uses explicit Result handling with validation before use
- Collection access in public APIs uses Option-returning methods (.get, .iter) rather than panicking operations
- Clippy lints for indexing_slicing and unwrap_used produce no warnings in mdtest crate
- Code review checklist confirms validated types for all public API parameters
- Security-focused code review approves all changes to public API surfaces

<enforcement>
Claude Code MUST NOT skip or defer verification. All public API functions must be audited for compliance with R-VALIDATE-001 through R-VALIDATE-006 before changes are accepted. Violations trigger CI pipeline failure and code review block.
</enforcement>