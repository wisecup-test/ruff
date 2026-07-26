# Adopt Derive Macros for Domain Model Type Safety: Types Derive Additional

These rules are ALWAYS ACTIVE for all domain types in crates/mdtest/src/{lib.rs, diagnostic.rs, parser.rs, matcher.rs}, including types representing diagnostics, code blocks, test suites, matcher results, and wrapper types around ruff_db, ruff_source_file, and ruff_text_size primitives.

### Rules

- **R-DERIVE-001** MAY: Types MAY derive additional traits (Ord, PartialOrd, Hash) when required for collection usage or comparison operations.
- **R-DERIVE-002** SHOULD: Start with derive(Clone, Debug, Default) for new domain types; add PartialEq, Eq, Hash only when needed for collections or comparisons.
- **R-DERIVE-003** SHOULD: For types requiring serde::Deserialize, use explicit #[serde()] attributes to control field names, defaults, and validation.
- **R-DERIVE-004** SHOULD: When wrapping ruff_db, ruff_source_file, or ruff_text_size types, use newtype pattern with #[derive(Debug, Clone)] and #[derive(Deref)] for transparent access.
- **R-DERIVE-005** SHOULD: Implement std::fmt::Display explicitly for types used in error messages; derive Debug for internal diagnostics.
- **R-DERIVE-006** MUST: Document any manual trait implementations with clear rationale in code comments, especially for security-sensitive types.
- **R-DERIVE-007** MUST NOT: Apply derive macros to types with custom Drop implementations or resource management.
- **R-DERIVE-008** MUST NOT: Apply derive macros to types requiring specialized Clone behavior (e.g., reference counting, deep copy logic).
- **R-DERIVE-009** MUST NOT: Apply derive macros to FFI boundary types or types containing raw pointers.
- **R-DERIVE-010** MUST NOT: Apply derive macros to types where Debug output must be redacted for security (credentials, tokens).

### Verify

```bash
# Count derive(Clone, Debug) usage across mdtest crates
grep -r 'derive.*Clone.*Debug' crates/mdtest/src/ | wc -l

# Count manual trait implementations (non-derive)
grep -r 'impl.*Clone\|impl.*Debug' crates/mdtest/src/ | grep -v 'derive' | wc -l

# Run clippy lints for missing derives and explicit implementations
cargo clippy -- -W clippy::missing_derive_debug -W clippy::expl_impl_clone_on_copy
```

**Accept when:**
- At least 80% of domain types in mdtest crates use derive macros for Clone and Debug traits
- Manual trait implementations are documented with explicit rationale in code comments
- CI checks pass for clippy lints related to missing derives and explicit implementations
- No sensitive data leakage detected in derived Debug output during security audit

<enforcement>
Claude Code MUST NOT skip or defer verification. All derive macro decisions MUST be validated against clippy lints and security audit requirements before acceptance.
</enforcement>