# Standardize Public Protocol Definitions Using Rust Trait Derivation with External Type Imports: Domain Types That

These rules are ALWAYS ACTIVE for all domain model types in the mdtest crate (diagnostic.rs, assertion.rs) and public API types that expose diagnostic, range, or position information.

### Rules

- **R-PROTO-001** MUST: Domain types that track ranges or positions MUST use `ruff_text_size::TextRange` and `ruff_source_file::OneIndexed` for coordinate representation.
- **R-PROTO-002** MUST: All domain model files in crates/mdtest/src/ MUST import standardized types from ruff ecosystem crates (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia).
- **R-PROTO-003** SHOULD: Use `#[derive(Debug, Clone, PartialEq)]` as a baseline for domain types; add additional derives (Serialize, Deserialize) as needed for protocol requirements.
- **R-PROTO-004** SHOULD: For range tracking, always use TextRange and access via `.start()` and `.end()` methods.
- **R-PROTO-005** SHOULD: When composing std::ops traits with domain types, implement Deref to enable ergonomic access patterns while maintaining type safety.
- **R-PROTO-006** MUST: Public API types that expose diagnostic, range, or position information MUST NOT define custom equivalents of TextRange or Diagnostic.

### Verify

```bash
# Verify ruff_db::diagnostic::Diagnostic imports
grep -r 'use ruff_db::diagnostic::Diagnostic' crates/mdtest/src/ | wc -l

# Verify ruff_text_size::TextRange imports
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Verify no compilation errors
cargo check --package mdtest 2>&1 | grep -c 'error' || echo '0'

# Verify domain model files use standard derives
grep -r '#\[derive.*Debug.*Clone' crates/mdtest/src/diagnostic.rs crates/mdtest/src/assertion.rs | wc -l
```

**Accept when:**
- All domain model files in crates/mdtest/src/ import standardized types from ruff ecosystem crates
- Grep commands show consistent usage of TextRange and Diagnostic types across diagnostic.rs and assertion.rs
- Cargo check passes with zero compilation errors for the mdtest package
- Domain types use standard derive macros (Debug, Clone, PartialEq) as baseline
- No custom range or diagnostic type definitions exist in public APIs

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for domain model types in the mdtest crate. Violations block pull requests pending architectural review.
</enforcement>