# Adopt Derive Macros for Domain Model Type Safety: Derive Macros Not

These rules are ALWAYS ACTIVE for all domain types in crates/mdtest/src/{lib.rs, diagnostic.rs, parser.rs, matcher.rs} and wrapper types around ruff_db, ruff_source_file, and ruff_text_size primitives.

### Rules

- **R-DERIVE-001** MUST_NOT: Derive macros MUST NOT be used for types containing raw pointers, file handles, or other non-Clone resources.
- **R-DERIVE-002** MUST: Start with derive(Clone, Debug, Default) for new domain types; add PartialEq, Eq, Hash only when needed for collections or comparisons.
- **R-DERIVE-003** MUST: For types requiring serde::Deserialize, use explicit #[serde()] attributes to control field names, defaults, and validation.
- **R-DERIVE-004** MUST: When wrapping ruff_db, ruff_source_file, or ruff_text_size types, use newtype pattern with #[derive(Debug, Clone)] and #[derive(Deref)] for transparent access.
- **R-DERIVE-005** MUST: Implement std::fmt::Display explicitly for types used in error messages; derive Debug for internal diagnostics.
- **R-DERIVE-006** MUST: Document any manual trait implementations with clear rationale in code comments, especially for security-sensitive types.
- **R-DERIVE-007** MUST_NOT: Derive macros MUST NOT be used for types with custom Drop implementations or resource management.
- **R-DERIVE-008** MUST_NOT: Derive macros MUST NOT be used for types requiring specialized Clone behavior (e.g., reference counting, deep copy logic).
- **R-DERIVE-009** MUST_NOT: Derive macros MUST NOT be used for FFI boundary types or types containing raw pointers.
- **R-DERIVE-010** MUST_NOT: Derive macros MUST NOT be used for types where Debug output must be redacted for security (credentials, tokens).
- **R-DERIVE-011** SHOULD: Audit all derived Debug implementations for sensitive fields; implement custom Debug with redaction where needed.
- **R-DERIVE-012** SHOULD: Profile clone operations in critical paths; consider Arc/Rc for shared ownership; add benchmarks for clone-heavy operations.
- **R-DERIVE-013** SHOULD: Validate input size and nesting depth before deserialization; use serde attributes to enforce limits; add fuzzing for deserialization paths.

### Verify

```bash
# Count derive(Clone, Debug) usage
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
Verified by: Automated clippy lints in CI pipeline checking for missing derives and unnecessary manual implementations.
Verified by: Code review checklist requiring justification for manual trait implementations.
Verified by: Security audit of derived Debug implementations for sensitive data exposure.
Violation handling: CI build fails if clippy lints detect missing derives on eligible types.
Violation handling: Code review blocks merge if manual implementations lack documented rationale.
Violation handling: Security team review required for any custom Debug/Clone implementations on types handling external input.
Exception process: Document exception rationale in code comments with reference to policy exception ID (EXC-001, EXC-002).
Exception process: Obtain approval from security team for sensitive data handling exceptions.
Exception process: Add #[allow(clippy::...)] with explanation for legitimate manual implementations.
Exception process: Review exceptions quarterly to determine if pattern has changed or exception is still valid.
Claude Code MUST NOT skip or defer verification.
</enforcement>