# Standardize Core Library Imports for Domain Model Construction: Domain Models Import

These rules are ALWAYS ACTIVE for all domain model files in the mdtest crate (lib.rs, diagnostic.rs, parser.rs, matcher.rs) that construct types for diagnostics, parsing, and test execution.

### Rules

- **R-55-001** MUST: Domain models MUST import `ruff_db::diagnostic::Diagnostic` for diagnostic-related modules to ensure integration with the Ruff ecosystem.
- **R-55-002** MUST: Domain models MUST import `ruff_text_size::TextRange` for source code position handling to maintain coherent type systems across all four modules.
- **R-55-003** MUST: Domain models MUST import `camino::Utf8Path` for all file path parameters in public APIs to enforce UTF-8 validity at compile time.
- **R-55-004** SHOULD: Domain models SHOULD import `std::fmt` and `colored::Colorize` for consistent diagnostic output formatting across all modules.
- **R-55-005** MAY: Domain models MAY import `std::backtrace::BacktraceStatus` for error context when diagnostic detail is valuable.

### Verify

```bash
# Verify camino::Utf8Path usage in domain model files
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Verify ruff_text_size::TextRange usage in domain model files
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Check for unused import warnings in mdtest package
cargo build --package mdtest 2>&1 | grep -c 'unused import' || echo 0

# Verify diagnostic modules import ruff_db::diagnostic::Diagnostic
grep -r 'use ruff_db::diagnostic::Diagnostic' crates/mdtest/src/diagnostic.rs
```

**Accept when:**
- All domain model files (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import `camino::Utf8Path` for file path handling
- Diagnostic-related modules import `ruff_db::diagnostic::Diagnostic` and `ruff_text_size::TextRange`
- No unused import warnings appear in `cargo build` output for the mdtest package
- Code review checklist verifies import consistency in new domain model modules
- Clippy detects no unused imports or non-idiomatic patterns in domain models

<enforcement>
Claude Code MUST NOT skip or defer verification. Pull requests introducing domain models without required MUST imports (R-55-001, R-55-002, R-55-003) are blocked until corrected. Clippy warnings for unused imports must be resolved before merge. Violations of SHOULD rules trigger review comments but do not block merge if justified. Exceptions to MUST rules require architectural review and documentation in module-level comments.
</enforcement>