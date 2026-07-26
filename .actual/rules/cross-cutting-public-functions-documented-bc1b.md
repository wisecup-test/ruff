# Enforce Public API Surface Contracts Through Explicit Visibility Markers: Public Functions Documented

These rules are ALWAYS ACTIVE for all Rust modules defining public APIs (lib.rs, parser.rs, matcher.rs) and functions serving as entry points for external consumers.

### Rules

- **R-PUB-001** MUST: All public API functions MUST be explicitly marked with the `pub` visibility modifier.
- **R-PUB-002** SHOULD: Public API functions SHOULD be documented with rustdoc comments including purpose, parameters, return values, and error conditions.
- **R-PUB-003** SHOULD: Public type definitions and traits exposed across crate boundaries SHOULD include documentation explaining their role in the public API contract.
- **R-PUB-004** MAY: Internal functions requiring visibility within the crate but not external exposure MAY use `pub(crate)` visibility modifier.

### Verify

```bash
# Count public functions across target modules
grep -r 'pub fn' crates/mdtest/src/ | wc -l

# List all public functions in scope modules
rg '^pub fn' crates/mdtest/src/lib.rs crates/mdtest/src/parser.rs crates/mdtest/src/matcher.rs

# Generate documentation and check for warnings
cargo doc --no-deps --document-private-items 2>&1 | grep -i warning

# Verify missing_docs lint is enabled
cargo clippy --all-targets -- -W missing_docs 2>&1 | grep -E '(warning|error).*missing_docs'
```

**Accept when:**
- All public API functions are explicitly marked with `pub` visibility modifier
- Grep commands identify consistent use of `pub fn` patterns across lib.rs, parser.rs, and matcher.rs
- Cargo doc generates documentation without warnings for public API surface
- All public functions have rustdoc comments with at minimum a description of purpose
- No clippy missing_docs warnings are present for public items

<enforcement>
Claude Code MUST NOT skip or defer verification. All public functions must be explicitly marked and documented before code review approval.
</enforcement>