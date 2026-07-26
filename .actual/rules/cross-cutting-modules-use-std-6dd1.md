# Standardize Core Rust Library Dependencies for Testing Infrastructure: Modules Use Std

These rules are ALWAYS ACTIVE for all Rust modules within the mdtest crate and all library dependency declarations in testing infrastructure components located in `crates/mdtest/src/`.

### Rules

- **R-MDTEST-001** MAY: Modules MAY use std::sync::LazyLock for compile-time initialization of static resources such as regex patterns.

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
- All modules in crates/mdtest/src/ use ruff_db types for file and diagnostic abstractions with no direct std::path::Path usage except at documented FFI boundaries (EXC-001)
- Text range operations consistently use ruff_text_size::TextRange and ruff_source_file::OneIndexed across parsing, matching, and diagnostic modules
- File path handling uses camino::Utf8Path throughout with explicit error handling for non-UTF-8 paths at system boundaries
- Cargo.toml declares all required dependencies (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia, camino, colored, serde) with pinned versions
- std::sync::LazyLock is used appropriately for static resource initialization where applicable

<enforcement>
Claude Code MUST NOT skip or defer verification. All verification commands MUST pass before accepting changes to mdtest module dependencies. Violations detected by CI pipeline MUST be resolved or documented as approved exceptions before merge.
</enforcement>