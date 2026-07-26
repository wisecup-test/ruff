# Adopt Derive Macros for Domain Model Type Safety: Domain Types Diagnostic

These rules are ALWAYS ACTIVE for all domain types in `crates/mdtest/src/{lib.rs, diagnostic.rs, parser.rs, matcher.rs}` and related modules handling diagnostics, code blocks, test suites, matcher results, and wrapper types around ruff primitives.

### Rules

- **R-DERIVE-001** MUST: Domain types in diagnostic, parser, and matcher modules MUST use derive macros for Clone, Debug, and Default traits rather than manual implementations, except where policy exceptions apply.
- **R-DERIVE-002** MUST: Types with custom Drop implementations or resource management MUST NOT use derive(Clone) without explicit justification and security review.
- **R-DERIVE-003** MUST: Types requiring specialized Clone behavior (reference counting, deep copy logic) MUST NOT use derive(Clone) without documented rationale.
- **R-DERIVE-004** MUST: FFI boundary types or types containing raw pointers MUST NOT use derive(Clone) without explicit safety documentation.
- **R-DERIVE-005** MUST: Types where Debug output must be redacted for security (credentials, tokens, sensitive paths) MUST implement custom Debug with redaction logic rather than derive(Debug).
- **R-DERIVE-006** SHOULD: Wrapper types around ruff_db, ruff_source_file, and ruff_text_size primitives SHOULD use the newtype pattern with #[derive(Debug, Clone)] and #[derive(Deref)] for transparent access.
- **R-DERIVE-007** SHOULD: Types used in error messages SHOULD implement std::fmt::Display explicitly while using derive(Debug) for internal diagnostics.
- **R-DERIVE-008** SHOULD: Configuration and directive types requiring deserialization SHOULD use explicit #[serde()] attributes to control field names, defaults, and validation.
- **R-DERIVE-009** MAY: Manual trait implementations MAY be used only when documented with clear rationale in code comments and approved via exception process (EXC-001, EXC-002).

### Verify

```bash
# Count derive macro usage for Clone and Debug
grep -r 'derive.*Clone.*Debug' crates/mdtest/src/ | wc -l

# Count manual trait implementations (excluding derives)
grep -r 'impl.*Clone\|impl.*Debug' crates/mdtest/src/ | grep -v 'derive' | wc -l

# Run clippy lints for missing derives and explicit implementations
cargo clippy -- -W clippy::missing_derive_debug -W clippy::expl_impl_clone_on_copy

# Verify no sensitive data patterns in derived Debug output
grep -r '#\[derive.*Debug' crates/mdtest/src/ | xargs -I {} sh -c 'echo "Checking: {}"; grep -A 5 "{}" | grep -E "password|token|secret|credential"' || echo "No obvious sensitive patterns found"
```

**Accept when:**
- At least 80% of domain types in mdtest crates use derive macros for Clone and Debug traits
- Manual trait implementations are documented with explicit rationale in code comments
- CI checks pass for clippy lints related to missing derives and explicit implementations
- No sensitive data leakage detected in derived Debug output during security audit
- All exceptions reference policy exception IDs (EXC-001, EXC-002) with documented approval

<enforcement>
Claude Code MUST NOT skip or defer verification. All domain types MUST be audited for compliance with R-DERIVE-001 through R-DERIVE-009. Manual implementations MUST include documented rationale. Security team review is MANDATORY for any custom Debug/Clone implementations on types handling external input or sensitive data.
</enforcement>