# Adopt Rust Derive Macros for Domain Type Modeling: Domain Types Use

These rules are ALWAYS ACTIVE for all domain types in the mdtest crate, including diagnostics, code blocks, test suites, matchers, directives, and configuration structures.

### Rules

- **R-DERIVE-001** MUST: Domain types MUST use derive macros for standard traits (Clone, Debug, Default, Deserialize) rather than manual implementations.
- **R-DERIVE-002** MUST: Configuration structures requiring deserialization from external formats MUST derive Deserialize.
- **R-DERIVE-003** MUST: Value types requiring copy or clone semantics MUST derive Clone.
- **R-DERIVE-004** MUST: Types used in public API contracts MUST derive Debug for developer experience.
- **R-DERIVE-005** SHOULD: Use #[derive(Clone, Debug)] as the baseline for most domain types unless specific traits are not needed.
- **R-DERIVE-006** SHOULD: Consider Default derive only when zero-initialization makes semantic sense for the domain concept.
- **R-DERIVE-007** SHOULD: Document in code comments when a type intentionally does NOT derive a standard trait and why.
- **R-DERIVE-EX-001** MAY: A domain type may use custom Debug formatting for security (e.g., redacting sensitive data) or usability (e.g., complex nested structures) with documented rationale.
- **R-DERIVE-EX-002** MAY: A type may use custom Clone implementation to manage reference counting or deep copy semantics with documented rationale.

### Verify

```bash
# Count derive macro usage for standard traits
grep -r '#\[derive(' crates/mdtest/src/ | grep -E '(Clone|Debug|Default|Deserialize)' | wc -l

# Count manual implementations of standard traits
rg 'impl (Clone|Debug|Default) for' crates/mdtest/src/ --count

# Run tests to verify derive behavior
cargo test --package mdtest -- --nocapture 2>&1 | grep -i 'derive'
```

**Accept when:**
- Grep shows derive macros are used for standard traits across domain types in mdtest crate
- Manual implementations of Clone, Debug, Default are minimal (less than 10% of types)
- All diagnostic and configuration types derive Debug and Deserialize respectively
- No test failures related to derived trait implementations

<enforcement>
Claude Code MUST NOT skip or defer verification. All new domain types MUST be checked against R-DERIVE-001 through R-DERIVE-007. Exceptions require documented rationale and code review approval per R-DERIVE-EX-001 and R-DERIVE-EX-002.
</enforcement>