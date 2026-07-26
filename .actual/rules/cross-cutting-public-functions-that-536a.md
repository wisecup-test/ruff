# Standardize Public API Contracts Using Rust Visibility and Explicit Exports: Public Functions That

These rules are ALWAYS ACTIVE for all public functions and types in the mdtest crate (lib.rs, parser.rs, matcher.rs) that expose error conditions or form part of the external testing framework API.

### Rules

- **R-PUB-001** MUST: Public functions that expose error conditions MUST use explicit error reporting functions (write_error, write_inconsistency) rather than panicking.
- **R-PUB-002** MUST: All public functions and types MUST have explicit `pub` visibility markers; prefer `pub(crate)` for cross-module internal APIs.
- **R-PUB-003** MUST: Public data structures MUST derive at least one standard trait (Clone, Debug, Default, or Deserialize) unless custom behavior is required.
- **R-PUB-004** SHOULD: All public functions and types SHOULD be documented with rustdoc comments explaining purpose, usage, and stability guarantees.
- **R-PUB-005** SHOULD: Public API exports SHOULD be grouped at the crate root (lib.rs) using `pub use` to create a clean, discoverable interface.
- **R-PUB-006** MAY: Use the `#[non_exhaustive]` attribute on public enums and structs to allow future field additions without breaking changes.

### Verify

```bash
# Count public function and type declarations
grep -r 'pub fn\|pub struct\|pub enum\|pub trait' crates/mdtest/src/ | wc -l

# Generate and verify public API documentation
cargo doc --no-deps --package mdtest && echo 'Public API documentation generated'

# Count derive macros on public types
rg '#\[derive\(' crates/mdtest/src/ | grep -E '(Clone|Debug|Default|Deserialize)' | wc -l

# Verify no panics in public error-handling functions
grep -A 5 'pub fn.*write_error\|pub fn.*write_inconsistency' crates/mdtest/src/ | grep -c 'panic!' || echo 'No panics detected in error functions'
```

**Accept when:**
- All public functions in lib.rs, parser.rs, and matcher.rs have explicit `pub` visibility markers
- Public data structures derive at least one standard trait (Clone, Debug, Default, or Deserialize)
- Cargo doc generates complete API documentation for all public items without warnings
- Public error-handling functions (write_error, write_inconsistency) do not contain panic! calls
- Public API exports are organized at the crate root for discoverability

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review and CI pipeline enforcement. Violations block merge and require explicit exception approval from the module owner.
</enforcement>