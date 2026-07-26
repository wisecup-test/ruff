# Standardize Core Library Imports for Domain Model Construction: Parser Domain Models

These rules are ALWAYS ACTIVE for all domain model files in the mdtest crate (lib.rs, diagnostic.rs, parser.rs, matcher.rs) that construct parsers, diagnostics, and test execution models.

### Rules

- **R-55-001** MUST: Parser domain models MUST import `ruff_python_ast::PySourceType` and `ruff_python_trivia::Cursor` for Python source code analysis.
- **R-55-002** MUST: All domain model files MUST import `camino::Utf8Path` for file path handling in public APIs to enforce UTF-8 validity at compile time.
- **R-55-003** MUST: Diagnostic-related modules MUST import `ruff_db::diagnostic::Diagnostic` and `ruff_text_size::TextRange` for source code position tracking.
- **R-55-004** SHOULD: Parser domain models SHOULD import `std::backtrace`, `std::fmt`, `std::ops`, `std::borrow`, `std::cmp`, and `std::sync` from the standard library for consistent domain modeling patterns.
- **R-55-005** SHOULD: Use `ruff_text_size::TextRange` for source code positions and `std::ops::Range` for generic indexing operations; the former integrates with ruff_db diagnostics.
- **R-55-006** SHOULD: Apply `#[derive(Clone, Debug)]` to all domain model structs; add `serde::Deserialize` only when configuration parsing or serialization is required.
- **R-55-007** MAY: Convert `camino::Utf8Path` to `std::path::Path` only at OS boundaries where non-UTF-8 paths must be handled.

### Verify

```bash
# Count camino::Utf8Path imports across domain model files
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Count ruff_text_size::TextRange imports
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Check for unused import warnings
cargo build --package mdtest 2>&1 | grep -c 'unused import' || echo 0

# Verify ruff_python_ast and ruff_python_trivia imports in parser.rs
grep -E 'use ruff_python_(ast|trivia)' crates/mdtest/src/parser.rs | wc -l

# Verify ruff_db::diagnostic imports in diagnostic.rs
grep 'use ruff_db::diagnostic' crates/mdtest/src/diagnostic.rs | wc -l
```

**Accept when:**
- All domain model files (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import `camino::Utf8Path` for file path handling
- Diagnostic-related modules import `ruff_db::diagnostic::Diagnostic` and `ruff_text_size::TextRange`
- Parser domain models import `ruff_python_ast::PySourceType` and `ruff_python_trivia::Cursor`
- No unused import warnings appear in `cargo build` output for the mdtest package
- All domain model structs apply `#[derive(Clone, Debug)]` consistently

<enforcement>
Claude Code MUST NOT skip or defer verification. All R-55-### rules must be checked during code review and CI pipeline execution. Violations of MUST rules (R-55-001, R-55-002, R-55-003) block merge; violations of SHOULD/MAY rules require justification in code review comments.
</enforcement>