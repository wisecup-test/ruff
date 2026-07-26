# Standardize Core Library Dependencies for Public API Modules: Public Modules Use

These rules are ALWAYS ACTIVE for all public API modules in crates/mdtest/src/ that expose public APIs (pub mod, pub fn, pub struct), including modules handling diagnostics, parsing, matching, and test execution with integration points to the Ruff ecosystem.

### Rules

- **R-PUBAPI-001** SHOULD: Public API modules SHOULD use camino::Utf8Path for UTF-8 path handling instead of std::path::Path.
- **R-PUBAPI-002** SHOULD: Public API modules SHOULD import and use ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, and standard library components as core dependencies.
- **R-PUBAPI-003** MUST: Public API modules MUST NOT import unapproved dependencies outside the core library set without architectural review and explicit ADR update.
- **R-PUBAPI-004** SHOULD: New public API modules SHOULD copy the import structure from existing modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) as a template.

### Verify

```bash
# Verify required imports in core public API files
grep -r 'use ruff_db' crates/mdtest/src/*.rs | grep -E '(lib|diagnostic|parser|matcher)\.rs'
grep -r 'use ruff_source_file::OneIndexed' crates/mdtest/src/*.rs
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/*.rs

# Verify dependency tree includes Ruff ecosystem libraries
cargo tree -p mdtest --edges normal | grep -E '(ruff_db|ruff_source_file|ruff_text_size)'

# Verify camino::Utf8Path usage in public modules
grep -r 'use camino::Utf8Path' crates/mdtest/src/*.rs | grep -E '(lib|diagnostic|parser|matcher)\.rs'
```

**Accept when:**
- All public API modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import ruff_db, ruff_source_file, and ruff_text_size
- grep commands successfully identify the required imports in all four core public API files
- cargo tree confirms that mdtest depends on the specified Ruff ecosystem libraries
- Public API modules use camino::Utf8Path for path handling
- No unapproved dependencies appear in public API module imports

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline checks using grep patterns verify required imports in public API modules. Code review checklist requires verification of core dependency usage in new public modules. cargo-deny configuration prevents unapproved dependencies in public API surface. Violations result in CI build failure and require architectural review.
</enforcement>