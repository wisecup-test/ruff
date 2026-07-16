# Standardize Public Protocol Definitions Using Rust Trait Derivation with External Type Imports: Domain Models Use

These rules are ALWAYS ACTIVE for all domain model types in the mdtest crate (diagnostic.rs, assertion.rs) and public API types that expose diagnostic, range, or position information.

### Rules

- **R-PROTO-001** MAY: Domain models MAY use smallvec::SmallVec for collections that typically contain few elements to optimize memory layout.
- **R-PROTO-002** MUST: Domain models MUST import standardized types from ruff ecosystem crates (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia) before defining struct fields.
- **R-PROTO-003** MUST: Domain types MUST use #[derive(Debug, Clone, PartialEq)] as a baseline; add additional derives (Serialize, Deserialize) as needed for protocol requirements.
- **R-PROTO-004** MUST: Range tracking MUST always use TextRange and access via .start() and .end() methods.
- **R-PROTO-005** SHOULD: When composing std::ops traits with domain types, SHOULD implement Deref to enable ergonomic access patterns while maintaining type safety.
- **R-PROTO-006** MUST: Public API types that expose diagnostic, range, or position information MUST implement protocols using derive macros for consistency.

### Verify

```bash
# Verify ruff_db::diagnostic::Diagnostic imports
grep -r 'use ruff_db::diagnostic::Diagnostic' crates/mdtest/src/ | wc -l

# Verify ruff_text_size::TextRange imports
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Verify no compilation errors
cargo check --package mdtest 2>&1 | grep -c 'error' || echo '0'

# Verify domain types use standard derives
grep -r '#\[derive.*Debug.*Clone.*PartialEq' crates/mdtest/src/diagnostic.rs crates/mdtest/src/assertion.rs | wc -l
```

**Accept when:**
- All domain model files in crates/mdtest/src/ import standardized types from ruff ecosystem crates
- Grep commands show consistent usage of TextRange and Diagnostic types across diagnostic.rs and assertion.rs
- Cargo check passes with zero compilation errors for the mdtest package
- Domain types in diagnostic.rs and assertion.rs use standard derive macros (Debug, Clone, PartialEq)

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for domain model types in the mdtest crate. Violations must be caught during code review and CI pipeline checks.
</enforcement>