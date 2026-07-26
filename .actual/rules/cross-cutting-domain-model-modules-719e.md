# Standardize Core Library Imports for Domain Model Construction: Domain Model Modules

These rules are ALWAYS ACTIVE for domain model modules in the mdtest crate (lib.rs, diagnostic.rs, parser.rs, matcher.rs) that construct domain models for diagnostics, parsing, and test execution.

### Rules

- **R-55-001** MUST: Domain model modules MUST import std::ops types (Range, Deref) when modeling text ranges or position-based operations.
- **R-55-002** MUST: Diagnostic-related modules MUST import ruff_db::diagnostic::Diagnostic and ruff_text_size::TextRange for source code position handling.
- **R-55-003** MUST: All file path parameters in public APIs MUST use camino::Utf8Path to enforce UTF-8 validity at compile time.

### Verify

```bash
# Verify camino::Utf8Path usage in domain model files
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Verify ruff_text_size::TextRange usage in diagnostic modules
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Check for unused import warnings
cargo build --package mdtest 2>&1 | grep -c 'unused import' || echo 0
```

**Accept when:**
- All domain model files (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import camino::Utf8Path for file path handling
- Diagnostic-related modules import ruff_db::diagnostic::Diagnostic and ruff_text_size::TextRange
- No unused import warnings appear in cargo build output for the mdtest package
- std::ops types (Range, Deref) are imported in modules handling text ranges or position-based operations

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands must execute successfully and produce expected results before accepting changes to domain model modules.
</enforcement>