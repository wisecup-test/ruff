# Standardize Core Rust Library Dependencies for Testing Infrastructure: File Path Operations

These rules are ALWAYS ACTIVE for all Rust modules within the mdtest crate, specifically all files in `crates/mdtest/src/` including diagnostic formatting, test file parsing, pattern matching, and integration points with the ruff ecosystem.

### Rules

- **R-MDTEST-001** MUST: File path operations MUST use `camino::Utf8Path` instead of `std::path::Path` to enforce UTF-8 validity guarantees.
- **R-MDTEST-002** MUST: All file and diagnostic abstractions MUST use ruff_db types (`ruff_db::Db`, `ruff_db::files::File`, `ruff_db::diagnostic::Diagnostic`) at module boundaries.
- **R-MDTEST-003** MUST: Text range operations MUST consistently use `ruff_text_size::TextRange` and `ruff_source_file::OneIndexed` across parsing, matching, and diagnostic modules.
- **R-MDTEST-004** SHOULD: Diagnostic strings SHOULD apply the `colored::Colorize` trait before terminal output; colorization SHOULD be disabled when output is redirected to non-TTY destinations.
- **R-MDTEST-005** SHOULD: Configuration structs SHOULD derive `serde::Deserialize` to enable declarative test directives with `#[serde(rename_all = "kebab-case")]` for consistent YAML/TOML field naming.
- **R-MDTEST-006** MAY: `std::path::Path` MAY be used at documented FFI boundaries or OS-level system calls where UTF-8 guarantees cannot be maintained (EXC-001).
- **R-MDTEST-007** MAY: Alternative text range representations MAY be used for interoperability with external tools that do not use ruff_text_size types (EXC-002).

### Verify

```bash
# Verify no direct std::path::Path usage (except at documented FFI boundaries)
grep -r 'use std::path::Path' crates/mdtest/src/ | grep -v 'Utf8Path' && echo 'FAIL: Found std::path::Path usage' || echo 'PASS: No direct std::path::Path usage'

# Verify ruff_db imports are present
grep -r 'use ruff_db::' crates/mdtest/src/ && echo 'PASS: ruff_db imports found' || echo 'FAIL: Missing ruff_db imports'

# Verify camino::Utf8Path usage
grep -r 'use camino::Utf8Path' crates/mdtest/src/ && echo 'PASS: camino::Utf8Path usage found' || echo 'FAIL: Missing camino usage'

# Verify required dependencies are present in Cargo.toml
cargo tree -p mdtest | grep -E '(ruff_db|ruff_source_file|ruff_text_size|camino|colored|serde)' && echo 'PASS: Required dependencies present' || echo 'FAIL: Missing required dependencies'
```

**Accept when:**
- All modules in `crates/mdtest/src/` use ruff_db types for file and diagnostic abstractions with no direct `std::path::Path` usage except at documented FFI boundaries.
- Text range operations consistently use `ruff_text_size::TextRange` and `ruff_source_file::OneIndexed` across parsing, matching, and diagnostic modules.
- File path handling uses `camino::Utf8Path` throughout with explicit error handling for non-UTF-8 paths at system boundaries.
- `Cargo.toml` declares all required dependencies (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia, camino, colored, serde) with pinned versions.
- All verification commands pass without errors.

<enforcement>
Claude Code MUST NOT skip or defer verification. All verification commands MUST pass before accepting changes to mdtest modules. Pull requests introducing non-compliant dependencies MUST be blocked until architectural review. Existing violations MUST be tracked as technical debt with prioritized remediation.
</enforcement>