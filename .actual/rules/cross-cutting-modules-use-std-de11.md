# Standardize Core Rust Library Dependencies for Testing Infrastructure: Modules Use Std

These rules are ALWAYS ACTIVE for all Rust modules within the mdtest crate, specifically targeting library dependency declarations in testing infrastructure components across diagnostic reporting, source file parsing, and text manipulation workflows.

### Rules

- **R-MDTEST-001** SHOULD: Modules SHOULD use std::backtrace::BacktraceStatus for error context when diagnostic information requires stack trace details.
- **R-MDTEST-002** SHOULD: Replace std::path::Path with camino::Utf8Path in function signatures and struct fields to enforce UTF-8 validity at the type level.
- **R-MDTEST-003** SHOULD: Use ruff_db types at module boundaries (ruff_db::Db, ruff_db::files::File, ruff_db::diagnostic::Diagnostic) for all file and diagnostic operations.
- **R-MDTEST-004** SHOULD: Use ruff_text_size::TextRange and ruff_source_file::OneIndexed for all text position tracking across parsing, matching, and diagnostic modules.
- **R-MDTEST-005** SHOULD: Apply colored::Colorize trait to diagnostic strings before terminal output, ensuring colorization is disabled for non-TTY destinations.
- **R-MDTEST-006** SHOULD: Derive serde::Deserialize on configuration structs to enable declarative test directives with #[serde(rename_all = "kebab-case")] for consistent field naming.

### Verify

```bash
# Verify no direct std::path::Path usage except at documented FFI boundaries
grep -r 'use std::path::Path' crates/mdtest/src/ | grep -v 'Utf8Path' && echo 'FAIL: Found std::path::Path usage' || echo 'PASS: No direct std::path::Path usage'

# Verify ruff_db imports are present
grep -r 'use ruff_db::' crates/mdtest/src/ && echo 'PASS: ruff_db imports found' || echo 'FAIL: Missing ruff_db imports'

# Verify camino::Utf8Path usage
grep -r 'use camino::Utf8Path' crates/mdtest/src/ && echo 'PASS: camino::Utf8Path usage found' || echo 'FAIL: Missing camino usage'

# Verify required dependencies are present in Cargo.toml
cargo tree -p mdtest | grep -E '(ruff_db|ruff_source_file|ruff_text_size|camino|colored|serde)' && echo 'PASS: Required dependencies present' || echo 'FAIL: Missing required dependencies'
```

**Accept when:**
- All modules in crates/mdtest/src/ use ruff_db types for file and diagnostic abstractions with no direct std::path::Path usage except at documented FFI boundaries (EXC-001)
- Text range operations consistently use ruff_text_size::TextRange and ruff_source_file::OneIndexed across parsing, matching, and diagnostic modules
- File path handling uses camino::Utf8Path throughout with explicit error handling for non-UTF-8 paths at system boundaries
- Cargo.toml declares all required dependencies (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia, camino, colored, serde) with pinned versions
- Diagnostic output uses colored::Colorize trait with TTY detection for terminal colorization
- Configuration structs derive serde::Deserialize with kebab-case field naming conventions

<enforcement>
Claude Code MUST NOT skip or defer verification. All verification commands MUST pass before accepting changes to mdtest modules. Violations without documented exceptions (EXC-001 for FFI boundaries, EXC-002 for external tool interoperability) MUST be remediated or escalated for architectural review.
</enforcement>