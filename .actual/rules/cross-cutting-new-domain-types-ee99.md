# Adopt Derive Macros for Domain Model Type Safety: New Domain Types

These rules are ALWAYS ACTIVE for all new domain types in crates/mdtest/src/{lib.rs, diagnostic.rs, parser.rs, matcher.rs} and types representing diagnostics, code blocks, test suites, matcher results, and wrapper types around ruff_db, ruff_source_file, and ruff_text_size primitives.

### Rules

- **R-DERIVE-001** SHOULD: New domain types SHOULD derive standard traits (Clone, Debug, Default, PartialEq, Eq, Hash) unless specific business logic requires custom implementations.
- **R-DERIVE-002** MUST: Types with custom Drop implementations or resource management MUST NOT use derive(Clone) without explicit justification.
- **R-DERIVE-003** MUST: Types wrapping external resources (file handles, network connections) MUST NOT use derive(Clone) where it would be semantically incorrect.
- **R-DERIVE-004** MUST: Types containing fields that require custom formatting for security (e.g., redacting sensitive data in Debug output) MUST implement custom Debug instead of deriving.
- **R-DERIVE-005** SHOULD: Manual trait implementations SHOULD be documented with clear rationale in code comments, especially for security-sensitive types.
- **R-DERIVE-006** SHOULD: For types requiring serde::Deserialize, explicit #[serde()] attributes SHOULD be used to control field names, defaults, and validation.
- **R-DERIVE-007** SHOULD: std::fmt::Display SHOULD be implemented explicitly for types used in error messages; derive Debug for internal diagnostics.
- **R-DERIVE-008** MAY: Newtype patterns wrapping ruff_db, ruff_source_file, or ruff_text_size types MAY use #[derive(Debug, Clone)] and #[derive(Deref)] for transparent access.

### Verify

```bash
# Count derive macro usage for Clone and Debug
grep -r 'derive.*Clone.*Debug' crates/mdtest/src/ | wc -l

# Count manual trait implementations (excluding derives)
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
Claude Code MUST NOT skip or defer verification. All new domain types MUST be checked against these rules before acceptance. Security team review is required for any custom Debug/Clone implementations on types handling external input. Exceptions must be documented with reference to policy exception IDs (EXC-001, EXC-002) and approved by the security team.
</enforcement>