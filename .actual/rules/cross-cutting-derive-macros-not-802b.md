# Adopt Rust Derive Macros for Domain Type Modeling: Derive Macros Not

These rules are ALWAYS ACTIVE for domain types in the mdtest crate, including diagnostics, code blocks, test suites, matchers, directives, and configuration structures requiring standard trait implementations.

### Rules

- **R-DERIVE-001** MUST_NOT: Derive macros MUST_NOT be used for types requiring custom trait implementations with domain-specific logic.
- **R-DERIVE-002** MUST: Use `#[derive(Clone, Debug)]` as the baseline for most domain types unless specific traits are not needed.
- **R-DERIVE-003** MUST: Add `Deserialize` derive for configuration types that need to be loaded from external sources (TOML, JSON, etc.).
- **R-DERIVE-004** SHOULD: Consider `Default` derive only when zero-initialization makes semantic sense for the domain concept.
- **R-DERIVE-005** MUST: Document in code comments when a type intentionally does NOT derive a standard trait and why.
- **R-DERIVE-EX-001** MAY: A domain type may use custom Debug formatting for security (e.g., redacting sensitive data) or usability (e.g., complex nested structures) as an exception.
- **R-DERIVE-EX-002** MAY: A type may use custom Clone implementation to manage reference counting or deep copy semantics as an exception.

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
- No violations of R-DERIVE-001 are found in code review
- Custom trait implementations are documented with rationale in code comments

<enforcement>
Clause Code MUST NOT skip or defer verification. All new domain types must be reviewed against these rules during code review. Violations of R-DERIVE-001 require architecture review and documented exceptions.
</enforcement>