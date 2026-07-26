# Adopt Derive Macros for Domain Model Type Safety: Types Wrapping External

These rules are ALWAYS ACTIVE for all domain types in crates/mdtest/src/{lib.rs, diagnostic.rs, parser.rs, matcher.rs}, including types representing diagnostics, code blocks, test suites, matcher results, and wrapper types around ruff_db, ruff_source_file, and ruff_text_size primitives.

### Rules

- **R-DERIVE-001** SHOULD: Types wrapping external library types (ruff_db, ruff_source_file, ruff_text_size) SHOULD use newtype pattern with derived Deref for transparent access.
- **R-DERIVE-002** SHOULD: Start with derive(Clone, Debug, Default) for new domain types; add PartialEq, Eq, Hash only when needed for collections or comparisons.
- **R-DERIVE-003** SHOULD: For types requiring serde::Deserialize, use explicit #[serde()] attributes to control field names, defaults, and validation.
- **R-DERIVE-004** SHOULD: Implement std::fmt::Display explicitly for types used in error messages; derive Debug for internal diagnostics.
- **R-DERIVE-005** MUST: Document any manual trait implementations with clear rationale in code comments, especially for security-sensitive types.
- **R-DERIVE-006** MUST NOT: Apply derive macros to types with custom Drop implementations or resource management.
- **R-DERIVE-007** MUST NOT: Apply derive macros to types requiring specialized Clone behavior (e.g., reference counting, deep copy logic).
- **R-DERIVE-008** MUST NOT: Apply derive macros to FFI boundary types or types containing raw pointers.
- **R-DERIVE-009** MUST NOT: Apply derive macros to types where Debug output must be redacted for security (credentials, tokens).

### Verify

```bash
# Count derive macro usage for Clone and Debug
grep -r 'derive.*Clone.*Debug' crates/mdtest/src/ | wc -l

# Count manual trait implementations
grep -r 'impl.*Clone\|impl.*Debug' crates/mdtest/src/ | grep -v 'derive' | wc -l

# Run clippy lints for missing derives
cargo clippy -- -W clippy::missing_derive_debug -W clippy::expl_impl_clone_on_copy
```

**Accept when:**
- At least 80% of domain types in mdtest crates use derive macros for Clone and Debug traits
- Manual trait implementations are documented with explicit rationale in code comments
- CI checks pass for clippy lints related to missing derives and explicit implementations
- No sensitive data leakage detected in derived Debug output during security audit

<enforcement>
Clause Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review and CI pipeline enforcement. Violations block merge unless documented exceptions (EXC-001, EXC-002) are approved by the security team and module owners.
</enforcement>