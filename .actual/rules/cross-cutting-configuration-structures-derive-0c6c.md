# Standardize Core Rust Library Dependencies for Testing Infrastructure: Configuration Structures Derive

These rules are ALWAYS ACTIVE for all Rust modules within the mdtest crate, specifically targeting library dependency declarations in testing infrastructure components across diagnostic reporting, source file parsing, and text manipulation workflows.

### Rules

- **R-MDTEST-001** SHOULD: Configuration structures SHOULD derive `serde::Deserialize` for declarative test configuration parsing.
- **R-MDTEST-002** MUST: Use `ruff_db` types for file and diagnostic abstractions across all mdtest modules.
- **R-MDTEST-003** MUST: Replace `std::path::Path` with `camino::Utf8Path` in function signatures and struct fields; use `.try_into()` or `Utf8Path::from_path()` with explicit error handling at system boundaries.
- **R-MDTEST-004** MUST: Use `ruff_text_size::TextRange` and `ruff_source_file::OneIndexed` for all text position tracking; convert to/from byte offsets only at parser boundaries using documented conversion functions.
- **R-MDTEST-005** SHOULD: Apply `colored::Colorize` trait to diagnostic strings before terminal output; ensure colorization is disabled when output is redirected to non-TTY destinations.
- **R-MDTEST-006** MUST: Declare all required dependencies in Cargo.toml with pinned versions: `ruff_db`, `ruff_source_file`, `ruff_text_size`, `ruff_python_ast`, `ruff_python_trivia`, `camino`, `colored`, `serde`.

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

# Verify serde::Deserialize derives on configuration structures
grep -r '#\[derive.*Deserialize' crates/mdtest/src/ && echo 'PASS: serde::Deserialize derives found' || echo 'FAIL: Missing serde::Deserialize derives'
```

**Accept when:**
- All modules in `crates/mdtest/src/` use `ruff_db` types for file and diagnostic abstractions with no direct `std::path::Path` usage except at documented FFI boundaries (EXC-001)
- Text range operations consistently use `ruff_text_size::TextRange` and `ruff_source_file::OneIndexed` across parsing, matching, and diagnostic modules
- File path handling uses `camino::Utf8Path` throughout with explicit error handling for non-UTF-8 paths at system boundaries
- Cargo.toml declares all required dependencies (`ruff_db`, `ruff_source_file`, `ruff_text_size`, `ruff_python_ast`, `ruff_python_trivia`, `camino`, `colored`, `serde`) with pinned versions
- Configuration structures derive `serde::Deserialize` with `#[serde(rename_all = "kebab-case")]` for consistent YAML/TOML field naming
- All verification commands pass without exceptions or documented deviations

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules are mandatory for mdtest modules. Violations must be escalated to architecture review. Exceptions (EXC-001, EXC-002) require explicit documentation in module-level comments with ADR reference.
</enforcement>