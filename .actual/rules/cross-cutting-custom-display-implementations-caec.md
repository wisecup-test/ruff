# Adopt Rust Derive Macros for Domain Model Type Generation: Custom Display Implementations

These rules are ALWAYS ACTIVE for all struct and enum types in the mdtest crate modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs), configuration types requiring deserialization, diagnostic and error types, and data structures used in test parsing and matching logic.

### Rules

- **R-DERIVE-001** SHOULD: Custom Display implementations SHOULD be provided manually only when domain-specific formatting is required beyond Debug output.
- **R-DERIVE-002** MUST: Start with derive(Debug, Clone) for all new domain types unless there is a specific reason to omit them.
- **R-DERIVE-003** MUST: Add serde::Deserialize/Serialize derives for types that cross serialization boundaries (configuration, API responses, test fixtures).
- **R-DERIVE-004** SHOULD: Use #[derive(Default)] for types with sensible zero-value defaults to enable builder patterns and test fixtures.
- **R-DERIVE-005** MUST: When derive macros produce compiler errors with generic types, manually implement the trait with explicit bounds and document the reason in an inline comment.
- **R-DERIVE-006** MUST: All manual trait implementations MUST include inline comments explaining why derive macros are insufficient.

### Verify

```bash
# Count derive macro usage across mdtest crate
grep -r "#\[derive(" crates/mdtest/src/ | wc -l

# Count manual trait implementations (excluding those with justification comments)
grep -r "impl.*Debug.*for" crates/mdtest/src/ | grep -v "// custom" | wc -l

# Run clippy to detect missing derives
cargo clippy -- -W clippy::missing_derive
```

**Accept when:**
- At least 80% of domain types use derive macros for standard traits (Debug, Clone, PartialEq)
- Manual trait implementations include inline comments explaining why derive macros are insufficient
- All configuration types use serde derive macros for serialization
- clippy::missing_derive produces no warnings in CI pipeline

<enforcement>
Clause Code MUST NOT skip or defer verification. Code review MUST block merge if manual implementations lack justification comments. CI pipeline MUST fail if clippy::missing_derive warnings are present. Quarterly audits MUST identify candidates for conversion to derive macros.
</enforcement>