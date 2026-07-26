# Adopt Rust Derive Macros for Domain Type Modeling: Domain Types Derive

These rules are ALWAYS ACTIVE for all domain types in the mdtest crate, including diagnostics, code blocks, test suites, matchers, directives, and configuration structures.

### Rules

- **R-DERIVE-001** SHOULD: Domain types SHOULD derive Clone when value semantics are required for the type.
- **R-DERIVE-002** SHOULD: Domain types SHOULD derive Debug for consistent developer experience and debugging support.
- **R-DERIVE-003** SHOULD: Configuration structures SHOULD derive Deserialize when they require deserialization from external formats (TOML, JSON, etc.).
- **R-DERIVE-004** SHOULD: Domain types SHOULD consider Default derive only when zero-initialization makes semantic sense for the domain concept.
- **R-DERIVE-005** MUST: Types with custom trait implementations requiring domain-specific behavior MUST NOT be forced to use derives if manual implementations are necessary.
- **R-DERIVE-006** MUST: Types managing resources (file handles, database connections) where Drop semantics matter MUST NOT derive Clone without careful consideration.
- **R-DERIVE-007** MUST: Types with invariants that cannot be maintained by derived Default implementations MUST use constructor functions that enforce invariants instead.
- **R-DERIVE-008** MAY: Types requiring custom Debug formatting for security (redacting sensitive data) or usability (complex nested structures) MAY implement custom Debug instead of deriving.
- **R-DERIVE-009** MAY: Types requiring custom Clone implementation to manage reference counting or deep copy semantics MAY implement custom Clone instead of deriving.

### Verify

```bash
# Count derive macro usage for standard traits across mdtest crate
grep -r '#\[derive(' crates/mdtest/src/ | grep -E '(Clone|Debug|Default|Deserialize)' | wc -l

# Count manual implementations of standard traits
rg 'impl (Clone|Debug|Default) for' crates/mdtest/src/ --count

# Verify test suite passes
cargo test --package mdtest -- --nocapture 2>&1 | grep -i 'derive'
```

**Accept when:**
- Grep shows derive macros are used for standard traits across domain types in mdtest crate
- Manual implementations of Clone, Debug, Default are minimal (less than 10% of types)
- All diagnostic and configuration types derive Debug and Deserialize respectively
- Code review checklist verifies derive usage for new domain types
- Clippy lints detect manual implementations that could use derives
- CI pipeline grep checks confirm derive usage vs manual implementations ratio

<enforcement>
Clause Code MUST NOT skip or defer verification. All new domain types in mdtest MUST be reviewed against these rules during code review. Manual trait implementations require documented justification and architecture review approval.
</enforcement>