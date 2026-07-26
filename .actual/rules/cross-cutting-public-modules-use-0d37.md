# Standardize Core Library Dependencies for Public API Modules: Public Modules Use

These rules are ALWAYS ACTIVE for all public API modules in crates/mdtest/src/ that expose public APIs (pub mod, pub fn, pub struct), including modules handling diagnostics, parsing, matching, and test execution.

### Rules

- **R-PUBAPI-001** MUST: Public API modules MUST use ruff_db for database operations, file system access, and diagnostic handling.
- **R-PUBAPI-002** MUST: Public API modules MUST use ruff_source_file::OneIndexed for consistent line number handling across all diagnostic and parsing operations.
- **R-PUBAPI-003** MUST: Public API modules MUST use ruff_text_size::TextRange for consistent offset and text range handling to prevent off-by-one errors.
- **R-PUBAPI-004** MUST: Public API modules MUST NOT import dependencies outside the approved core library set (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia, standard library, camino::Utf8Path, colored).
- **R-PUBAPI-005** SHOULD: New public API modules SHOULD copy the import structure from existing modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) as a template.
- **R-PUBAPI-006** SHOULD: Projects SHOULD create a shared prelude module (e.g., crates/mdtest/src/prelude.rs) that re-exports the standard core dependencies for public API modules.

### Verify

```bash
# Verify ruff_db imports in public API modules
grep -r 'use ruff_db' crates/mdtest/src/*.rs | grep -E '(lib|diagnostic|parser|matcher)\.rs'

# Verify ruff_source_file::OneIndexed usage
grep -r 'use ruff_source_file::OneIndexed' crates/mdtest/src/*.rs

# Verify ruff_text_size::TextRange usage
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/*.rs

# Verify cargo dependency tree
cargo tree -p mdtest --edges normal | grep -E '(ruff_db|ruff_source_file|ruff_text_size)'
```

**Accept when:**
- All public API modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import ruff_db, ruff_source_file, and ruff_text_size
- grep commands successfully identify the required imports in all four core public API files
- cargo tree confirms that mdtest depends on the specified Ruff ecosystem libraries
- No public API modules import dependencies outside the approved core library set

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline checks using grep patterns MUST verify required imports in public API modules. Code review MUST require verification of core dependency usage in new public modules. Violations result in CI build failure and require architectural review before merge.
</enforcement>