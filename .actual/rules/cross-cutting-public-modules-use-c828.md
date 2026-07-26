# Standardize Core Library Dependencies for Public API Modules: Public Modules Use

These rules are ALWAYS ACTIVE for all public API modules in crates/mdtest/src/ that expose public APIs (pub mod, pub fn, pub struct), including modules handling diagnostics, parsing, matching, and test execution with integration points to the Ruff ecosystem.

### Rules

- **R-PUBAPI-001** SHOULD: Public API modules SHOULD use colored::Colorize for terminal output formatting in diagnostic and error reporting.
- **R-PUBAPI-002** MUST: Public API modules MUST import and use ruff_db, ruff_source_file, and ruff_text_size for consistent handling of diagnostics, source file operations, and text range calculations.
- **R-PUBAPI-003** MUST: Public API modules MUST NOT import dependencies outside the approved core library set (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia, colored, standard library, camino::Utf8Path) without architectural review and ADR update.
- **R-PUBAPI-004** SHOULD: New public API modules SHOULD copy the import structure from existing modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) as a template to maintain consistency.

### Verify

```bash
# Verify required imports in core public API files
grep -r 'use ruff_db' crates/mdtest/src/*.rs | grep -E '(lib|diagnostic|parser|matcher)\.rs'
grep -r 'use ruff_source_file::OneIndexed' crates/mdtest/src/*.rs
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/*.rs

# Verify dependency tree includes Ruff ecosystem libraries
cargo tree -p mdtest --edges normal | grep -E '(ruff_db|ruff_source_file|ruff_text_size)'

# Verify no unapproved dependencies in public modules
grep -E '^use [^(ruff_db|ruff_source_file|ruff_text_size|ruff_python_ast|ruff_python_trivia|colored|std|camino)]' crates/mdtest/src/lib.rs crates/mdtest/src/diagnostic.rs crates/mdtest/src/parser.rs crates/mdtest/src/matcher.rs
```

**Accept when:**
- All public API modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import ruff_db, ruff_source_file, and ruff_text_size
- grep commands successfully identify the required imports in all four core public API files
- cargo tree confirms that mdtest depends on the specified Ruff ecosystem libraries
- No unapproved dependencies are found in public API module imports
- CI pipeline checks pass for core dependency usage verification

<enforcement>
Claude Code MUST NOT skip or defer verification. All public API modules must be checked against the approved core library set before accepting changes. Violations must trigger CI build failure and require architectural review.
</enforcement>