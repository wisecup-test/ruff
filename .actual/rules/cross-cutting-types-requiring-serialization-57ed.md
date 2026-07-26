# Adopt Derive Macros for Domain Model Type Safety: Types Requiring Serialization

These rules are ALWAYS ACTIVE for all domain types in crates/mdtest/src/{lib.rs, diagnostic.rs, parser.rs, matcher.rs} and wrapper types around ruff_db, ruff_source_file, and ruff_text_size primitives.

### Rules

- **R-DERIVE-001** MUST: Types requiring serialization MUST derive `serde::Deserialize` with explicit attribute annotations for security-sensitive fields.
- **R-DERIVE-002** MUST: New domain types MUST derive `Clone`, `Debug`, and `Default` unless documented exceptions apply (EXC-001, EXC-002).
- **R-DERIVE-003** SHOULD: Implement `std::fmt::Display` explicitly for types used in error messages; derive `Debug` for internal diagnostics.
- **R-DERIVE-004** SHOULD: Use the newtype pattern with `#[derive(Debug, Clone)]` and `#[derive(Deref)]` when wrapping ruff_db, ruff_source_file, or ruff_text_size types.
- **R-DERIVE-005** MUST NOT: Apply `derive(Clone)` to types with custom Drop implementations or resource management without explicit justification.
- **R-DERIVE-006** MUST NOT: Apply `derive(Debug)` to types where output must be redacted for security (credentials, tokens) without implementing custom Debug with redaction.
- **R-DERIVE-007** SHOULD: Document any manual trait implementations with clear rationale in code comments, especially for security-sensitive types.

### Verify

```bash
# Count derive macro usage for Clone and Debug
grep -r 'derive.*Clone.*Debug' crates/mdtest/src/ | wc -l

# Count manual trait implementations (excluding derives)
grep -r 'impl.*Clone\|impl.*Debug' crates/mdtest/src/ | grep -v 'derive' | wc -l

# Run clippy lints for missing derives
cargo clippy -- -W clippy::missing_derive_debug -W clippy::expl_impl_clone_on_copy
```

**Accept when:**
- At least 80% of domain types in mdtest crates use derive macros for Clone and Debug traits
- Manual trait implementations are documented with explicit rationale in code comments
- CI checks pass for clippy lints related to missing derives and explicit implementations
- No sensitive data leakage detected in derived Debug output during security audit
- All types requiring serialization have explicit `#[serde()]` attributes on security-sensitive fields

<enforcement>
Claude Code MUST NOT skip or defer verification. All derive macro decisions MUST be justified in code comments when manual implementations are used. Security team review is REQUIRED for any custom Debug/Clone implementations on types handling external input.
</enforcement>