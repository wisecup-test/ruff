# Adopt Rust Derive Macros for Domain Type Modeling: Types Derive Default

These rules are ALWAYS ACTIVE for all domain types in the mdtest crate, including diagnostics, code blocks, test suites, matchers, directives, and configuration structures.

### Rules

- **R-DERIVE-001** MAY: Types MAY derive Default when zero-cost initialization semantics are appropriate for the domain concept.
- **R-DERIVE-002** MUST: Domain types MUST derive Clone and Debug as baseline implementations unless specific traits are not needed.
- **R-DERIVE-003** SHOULD: Configuration types SHOULD derive Deserialize when they need to be loaded from external sources (TOML, JSON, etc.).
- **R-DERIVE-004** MUST NOT: Types managing resources (file handles, database connections) MUST NOT derive Default where Drop semantics matter.
- **R-DERIVE-005** MUST NOT: Types with invariants that cannot be maintained by derived Default implementations MUST NOT use derived Default.
- **R-DERIVE-EX-001** MAY: A domain type MAY require custom Debug formatting for security (e.g., redacting sensitive data) or usability (e.g., complex nested structures) as an exception.
- **R-DERIVE-EX-002** MAY: A type MAY require custom Clone implementation to manage reference counting or deep copy semantics as an exception.

### Verify

```bash
# Count derive macro usage for standard traits
grep -r '#\[derive(' crates/mdtest/src/ | grep -E '(Clone|Debug|Default|Deserialize)' | wc -l

# Count manual implementations of standard traits
rg 'impl (Clone|Debug|Default) for' crates/mdtest/src/ --count

# Check test output for derive-related issues
cargo test --package mdtest -- --nocapture 2>&1 | grep -i 'derive'
```

**Accept when:**
- Grep shows derive macros are used for standard traits across domain types in mdtest crate
- Manual implementations of Clone, Debug, Default are minimal (less than 10% of types)
- All diagnostic and configuration types derive Debug and Deserialize respectively
- No clippy warnings about manual implementations that could use derives

<enforcement>
Claude Code MUST NOT skip or defer verification. All new domain types MUST be reviewed for appropriate derive macro usage before acceptance.
</enforcement>