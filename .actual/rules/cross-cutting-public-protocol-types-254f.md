# Standardize Public Protocol Definitions Using Rust Trait Derivation with External Type Imports: Public Protocol Types

These rules are ALWAYS ACTIVE for all domain model types in the mdtest crate (diagnostic.rs, assertion.rs) and public API types that expose diagnostic, range, or position information.

### Rules

- **R-PROTO-001** MUST: Public protocol types MUST use Rust's derive macro to generate standard trait implementations for domain models.
- **R-PROTO-002** MUST: All domain model types in mdtest crate MUST import standardized types from ruff ecosystem crates (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia).
- **R-PROTO-003** MUST: Range tracking types MUST use TextRange and access via .start() and .end() methods.
- **R-PROTO-004** SHOULD: Use #[derive(Debug, Clone, PartialEq)] as a baseline for domain types; add additional derives (Serialize, Deserialize) as needed for protocol requirements.
- **R-PROTO-005** SHOULD: When composing std::ops traits with domain types, implement Deref to enable ergonomic access patterns while maintaining type safety.
- **R-PROTO-006** MAY: Implement protocols using procedural macros instead of derive macros when derive macro limitations prevent required protocol implementations.

### Verify

```bash
# Verify ruff_db::diagnostic::Diagnostic imports
grep -r 'use ruff_db::diagnostic::Diagnostic' crates/mdtest/src/ | wc -l

# Verify ruff_text_size::TextRange imports
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Verify cargo check passes
cargo check --package mdtest 2>&1 | grep -c 'error' || echo '0'
```

**Accept when:**
- All domain model files in crates/mdtest/src/ import standardized types from ruff ecosystem crates
- Grep commands show consistent usage of TextRange and Diagnostic types across diagnostic.rs and assertion.rs
- Cargo check passes with zero compilation errors for the mdtest package
- All new domain types use #[derive(...)] macros for standard trait implementations
- No custom equivalents of TextRange or Diagnostic are defined in the codebase

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline MUST fail if domain types do not import required ruff ecosystem types. Pull requests introducing custom equivalents of TextRange or Diagnostic MUST be blocked pending architectural review.
</enforcement>