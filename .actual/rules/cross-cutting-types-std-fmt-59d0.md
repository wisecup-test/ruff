# Adopt Derive Macros for Domain Model Type Safety: Types Std Fmt

These rules are ALWAYS ACTIVE for all domain types in crates/mdtest/src/{lib.rs, diagnostic.rs, parser.rs, matcher.rs}, including types representing diagnostics, code blocks, test suites, matcher results, and wrapper types around ruff_db, ruff_source_file, and ruff_text_size primitives.

### Rules

- **R-DERIVE-001** MUST: Types using std::fmt traits (Display, Write, LowerHex) MUST implement them explicitly when custom formatting logic is required for error reporting.
- **R-DERIVE-002** MUST: New domain types MUST use derive(Clone, Debug, Default) as the default pattern; add PartialEq, Eq, Hash only when needed for collections or comparisons.
- **R-DERIVE-003** MUST: Types requiring serde::Deserialize MUST use explicit #[serde()] attributes to control field names, defaults, and validation.
- **R-DERIVE-004** MUST: When wrapping ruff_db, ruff_source_file, or ruff_text_size types, MUST use newtype pattern with #[derive(Debug, Clone)] and #[derive(Deref)] for transparent access.
- **R-DERIVE-005** MUST: Manual trait implementations MUST be documented with clear rationale in code comments, especially for security-sensitive types.
- **R-DERIVE-006** SHOULD: Implement std::fmt::Display explicitly for types used in error messages; derive Debug for internal diagnostics.
- **R-DERIVE-007** MAY: Types with custom Drop implementations, specialized Clone behavior, FFI boundary types, or types where Debug output must be redacted for security MAY be exempted from derive requirements with documented exception rationale.

### Verify

```bash
# Count derive usage across mdtest crates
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
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review and CI pipeline enforcement. Violations block merge unless documented exceptions are approved by the security team and code review.
</enforcement>