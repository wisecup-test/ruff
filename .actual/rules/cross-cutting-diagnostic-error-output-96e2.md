# Standardize Core Rust Library Dependencies for Testing Infrastructure: Diagnostic Error Output

These rules are ALWAYS ACTIVE for all Rust modules within the mdtest crate, specifically diagnostic formatting and error reporting code, test file parsing and code block extraction logic, pattern matching and snapshot comparison workflows, and integration points with ruff_db and ruff ecosystem types.

### Rules

- **R-DIAG-001** MUST: Diagnostic and error output formatting MUST use colored::Colorize for terminal output colorization.
- **R-DIAG-002** MUST: All modules in crates/mdtest/src/ MUST use ruff_db types for file and diagnostic abstractions with no direct std::path::Path usage except at documented FFI boundaries.
- **R-DIAG-003** MUST: Text range operations MUST consistently use ruff_text_size::TextRange and ruff_source_file::OneIndexed across parsing, matching, and diagnostic modules.
- **R-DIAG-004** MUST: File path handling MUST use camino::Utf8Path throughout with explicit error handling for non-UTF-8 paths at system boundaries.
- **R-DIAG-005** MUST: Cargo.toml MUST declare all required dependencies (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia, camino, colored, serde) with pinned versions.

### Verify

```bash
# Check for non-compliant std::path::Path usage
grep -r 'use std::path::Path' crates/mdtest/src/ | grep -v 'Utf8Path' && echo 'FAIL: Found std::path::Path usage' || echo 'PASS: No direct std::path::Path usage'

# Verify ruff_db imports are present
grep -r 'use ruff_db::' crates/mdtest/src/ && echo 'PASS: ruff_db imports found' || echo 'FAIL: Missing ruff_db imports'

# Verify camino::Utf8Path usage
grep -r 'use camino::Utf8Path' crates/mdtest/src/ && echo 'PASS: camino::Utf8Path usage found' || echo 'FAIL: Missing camino usage'

# Verify required dependencies are present in dependency tree
cargo tree -p mdtest | grep -E '(ruff_db|ruff_source_file|ruff_text_size|camino|colored|serde)' && echo 'PASS: Required dependencies present' || echo 'FAIL: Missing required dependencies'
```

**Accept when:**
- All modules in crates/mdtest/src/ use ruff_db types for file and diagnostic abstractions with no direct std::path::Path usage except at documented FFI boundaries
- Text range operations consistently use ruff_text_size::TextRange and ruff_source_file::OneIndexed across parsing, matching, and diagnostic modules
- File path handling uses camino::Utf8Path throughout with explicit error handling for non-UTF-8 paths at system boundaries
- Cargo.toml declares all required dependencies (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia, camino, colored, serde) with pinned versions
- colored::Colorize is applied to diagnostic strings before terminal output with colorization disabled for non-TTY destinations

<enforcement>
Claude Code MUST NOT skip or defer verification. All verification commands MUST pass before accepting changes to diagnostic error output infrastructure. CI pipeline MUST fail if verification commands detect violations. Pull requests introducing non-compliant dependencies are blocked until architectural review.
</enforcement>