# Adopt Rust Derive Macros for Domain Type Modeling: Types Modeling Diagnostic

These rules are ALWAYS ACTIVE for all domain types in the mdtest crate, including diagnostics, code blocks, test suites, matchers, directives, and configuration structures.

### Rules

- **R-DERIVE-001** MUST: Types modeling diagnostic information MUST derive Debug to support error reporting and tracing.
- **R-DERIVE-002** MUST: Configuration structures requiring deserialization from external formats MUST derive Deserialize.
- **R-DERIVE-003** SHOULD: Value types requiring copy or clone semantics SHOULD derive Clone.
- **R-DERIVE-004** SHOULD: Types used in public API contracts SHOULD derive Debug for developer experience.
- **R-DERIVE-005** MAY: Types MAY derive Default only when zero-initialization makes semantic sense for the domain concept.
- **R-DERIVE-EX-001** EXCEPTION: A domain type MAY use custom Debug formatting for security (e.g., redacting sensitive data) or usability (e.g., complex nested structures) with documented rationale and code review approval.
- **R-DERIVE-EX-002** EXCEPTION: A type MAY require custom Clone implementation to manage reference counting or deep copy semantics with documented rationale and code review approval.

### Verify

```bash
# Count derive macro usage for standard traits
grep -r '#\[derive(' crates/mdtest/src/ | grep -E '(Clone|Debug|Default|Deserialize)' | wc -l

# Count manual implementations of standard traits
rg 'impl (Clone|Debug|Default) for' crates/mdtest/src/ --count

# Run tests and check for derive-related issues
cargo test --package mdtest -- --nocapture 2>&1 | grep -i 'derive'

# Verify diagnostic types derive Debug
grep -r 'struct.*Diagnostic' crates/mdtest/src/ -A 5 | grep -E '#\[derive.*Debug' | wc -l

# Verify configuration types derive Deserialize
grep -r 'struct.*Config' crates/mdtest/src/ -A 5 | grep -E '#\[derive.*Deserialize' | wc -l
```

**Accept when:**
- Grep shows derive macros are used for standard traits across domain types in mdtest crate
- Manual implementations of Clone, Debug, Default are minimal (less than 10% of types)
- All diagnostic types derive Debug
- All configuration types derive Deserialize
- Custom Debug or Clone implementations are documented with rationale in code comments
- Custom implementations have been approved by code review

<enforcement>
Claude Code MUST NOT skip or defer verification. All new domain types in mdtest crate MUST be checked against these rules during code review. Violations MUST be addressed before merge.
</enforcement>