# Adopt Rust Derive Macros for Domain Type Modeling: Configuration Directive Types

These rules are ALWAYS ACTIVE for domain types in the mdtest crate, including diagnostics, code blocks, test suites, matchers, directives, and configuration structures.

### Rules

- **R-DERIVE-001** SHOULD: Configuration and directive types SHOULD derive Deserialize to support declarative test configuration.
- **R-DERIVE-002** SHOULD: Domain types SHOULD derive Clone and Debug as baseline implementations unless specific traits are not needed.
- **R-DERIVE-003** SHOULD: Default derive SHOULD only be used when zero-initialization makes semantic sense for the domain concept.
- **R-DERIVE-004** MUST NOT: Types with custom trait implementations requiring domain-specific behavior MUST NOT be forced to use derives.
- **R-DERIVE-005** MUST NOT: Types managing resources (file handles, database connections) where Drop semantics matter MUST NOT rely on derived implementations.
- **R-DERIVE-006** MUST NOT: Types with invariants that cannot be maintained by derived Default implementations MUST NOT use Default derive.
- **R-DERIVE-007** MAY: A domain type MAY require custom Debug formatting for security (e.g., redacting sensitive data) or usability (e.g., complex nested structures) — document rationale in code comments.
- **R-DERIVE-008** MAY: A type MAY require custom Clone implementation to manage reference counting or deep copy semantics — document rationale in code comments.

### Verify

```bash
# Count derive macro usage for standard traits
grep -r '#\[derive(' crates/mdtest/src/ | grep -E '(Clone|Debug|Default|Deserialize)' | wc -l

# Count manual implementations of standard traits
rg 'impl (Clone|Debug|Default) for' crates/mdtest/src/ --count

# Run tests and check for derive-related issues
cargo test --package mdtest -- --nocapture 2>&1 | grep -i 'derive'
```

**Accept when:**
- Grep shows derive macros are used for standard traits across domain types in mdtest crate
- Manual implementations of Clone, Debug, Default are minimal (less than 10% of types)
- All diagnostic and configuration types derive Debug and Deserialize respectively
- No test failures related to derive implementations

<enforcement>
Claude Code MUST NOT skip or defer verification. Code review checklist MUST verify derive usage for new domain types. Clippy lints MUST detect manual implementations that could use derives. CI pipeline MUST run grep checks counting derive usage vs manual implementations. Violations MUST be addressed via code review feedback requesting derive macros. Architecture review MUST be conducted for types with manual implementations to verify necessity. Exception process MUST include documentation of rationale in code comments and code review approval from module owner.
</enforcement>