# Standardize Core Library Dependencies for Public API Modules: Public Modules Use

These rules are ALWAYS ACTIVE for all public API modules in crates/mdtest/src/ that expose public APIs (pub mod, pub fn, pub struct), including modules handling diagnostics, parsing, matching, and test execution.

### Rules

- **R-PUBAPI-001** MAY: Public API modules MAY use serde::Deserialize for configuration and data structure deserialization.
- **R-PUBAPI-002** MUST: Public API modules MUST import and use ruff_db, ruff_source_file, and ruff_text_size for core operations.
- **R-PUBAPI-003** MUST: Public API modules MUST use ruff_text_size::TextRange and ruff_source_file::OneIndexed for consistent offset and line number handling.
- **R-PUBAPI-004** SHOULD: Public API modules SHOULD use standard library types (std::ops::Range, std::borrow::Cow) for zero-cost abstractions.
- **R-PUBAPI-005** SHOULD: Public API modules SHOULD use camino::Utf8Path for cross-platform path handling to prevent UTF-8 encoding issues.
- **R-PUBAPI-006** MUST NOT: Public API modules MUST NOT import dependencies outside the approved core library set without architectural review.

### Verify

```bash
# Verify required imports in all four core public API files
grep -r 'use ruff_db' crates/mdtest/src/*.rs | grep -E '(lib|diagnostic|parser|matcher)\.rs'
grep -r 'use ruff_source_file::OneIndexed' crates/mdtest/src/*.rs
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/*.rs

# Verify dependency tree includes Ruff ecosystem libraries
cargo tree -p mdtest --edges normal | grep -E '(ruff_db|ruff_source_file|ruff_text_size)'
```

**Accept when:**
- All public API modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import ruff_db, ruff_source_file, and ruff_text_size
- grep commands successfully identify the required imports in all four core public API files
- cargo tree confirms that mdtest depends on the specified Ruff ecosystem libraries
- No public API modules import dependencies outside the approved core library set

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline checks using grep patterns MUST verify required imports in public API modules. Code review MUST require verification of core dependency usage in new public modules. cargo-deny configuration MUST prevent unapproved dependencies in public API surface. Violations result in CI build failure and require architectural review.
</enforcement>