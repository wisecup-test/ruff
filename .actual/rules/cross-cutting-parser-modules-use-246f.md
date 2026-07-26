# Standardize Core Rust Library Dependencies for Testing Infrastructure: Parser Modules Use

These rules are ALWAYS ACTIVE for all Rust modules within the mdtest crate, specifically diagnostic.rs, parser.rs, matcher.rs, and lib.rs, and apply to all library dependency declarations in testing infrastructure components.

### Rules

- **R-PARSER-001** SHOULD: Parser modules SHOULD use ruff_python_ast::PySourceType and ruff_python_trivia::Cursor for Python source code analysis.
- **R-PARSER-002** MUST: Replace std::path::Path with camino::Utf8Path in function signatures and struct fields; use .try_into() or Utf8Path::from_path() with explicit error handling at system boundaries.
- **R-PARSER-003** MUST: Use ruff_text_size::TextRange and ruff_source_file::OneIndexed for all text position tracking; convert to/from byte offsets only at parser boundaries using documented conversion functions.
- **R-PARSER-004** MUST: Import ruff_db types at module boundaries: use ruff_db::Db, ruff_db::files::File, ruff_db::diagnostic::Diagnostic for all file and diagnostic operations.
- **R-PARSER-005** SHOULD: Apply colored::Colorize trait to diagnostic strings before terminal output; ensure colorization is disabled when output is redirected to non-TTY destinations.
- **R-PARSER-006** SHOULD: Derive serde::Deserialize on configuration structs to enable declarative test directives; use #[serde(rename_all = "kebab-case")] for consistent YAML/TOML field naming.

### Verify

```bash
# Check for direct std::path::Path usage (excluding Utf8Path)
grep -r 'use std::path::Path' crates/mdtest/src/ | grep -v 'Utf8Path' && echo 'FAIL: Found std::path::Path usage' || echo 'PASS: No direct std::path::Path usage'

# Verify ruff_db imports are present
grep -r 'use ruff_db::' crates/mdtest/src/ && echo 'PASS: ruff_db imports found' || echo 'FAIL: Missing ruff_db imports'

# Verify camino::Utf8Path usage
grep -r 'use camino::Utf8Path' crates/mdtest/src/ && echo 'PASS: camino::Utf8Path usage found' || echo 'FAIL: Missing camino usage'

# Verify required dependencies are declared
cargo tree -p mdtest | grep -E '(ruff_db|ruff_source_file|ruff_text_size|camino|colored|serde)' && echo 'PASS: Required dependencies present' || echo 'FAIL: Missing required dependencies'
```

**Accept when:**
- All modules in crates/mdtest/src/ use ruff_db types for file and diagnostic abstractions with no direct std::path::Path usage except at documented FFI boundaries.
- Text range operations consistently use ruff_text_size::TextRange and ruff_source_file::OneIndexed across parsing, matching, and diagnostic modules.
- File path handling uses camino::Utf8Path throughout with explicit error handling for non-UTF-8 paths at system boundaries.
- Cargo.toml declares all required dependencies (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia, camino, colored, serde) with pinned versions.
- Exception EXC-001 (std::path::Path for FFI boundaries or OS-level system calls) and EXC-002 (alternative text range representations for external tool interoperability) are documented in module-level comments with ADR reference.

<enforcement>
Claude Code MUST NOT skip or defer verification. All verification commands MUST pass before accepting changes to mdtest parser modules. Violations detected by CI pipeline MUST block pull requests until architectural review and remediation are complete.
</enforcement>