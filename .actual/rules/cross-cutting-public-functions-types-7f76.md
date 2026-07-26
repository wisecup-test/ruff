# Standardize Public API Contracts Using Rust Visibility and Explicit Exports: Public Functions Types

These rules are ALWAYS ACTIVE for all public API functions, types, and data structures in the mdtest crate (lib.rs, parser.rs, matcher.rs) and any modules exposing external interfaces.

### Rules

- **R-PUB-001** MUST: All public API functions and types MUST use explicit `pub` visibility markers rather than relying on default module visibility.
- **R-PUB-002** MUST: Use `pub(crate)` for cross-module internal APIs that should not be part of the external contract.
- **R-PUB-003** SHOULD: Apply derive macros (Clone, Debug, Default, Deserialize) to public data structures unless custom behavior is required.
- **R-PUB-004** SHOULD: Group public API exports at the crate root (lib.rs) using `pub use` to create a clean, discoverable interface.
- **R-PUB-005** SHOULD: Document all public functions and types with rustdoc comments explaining purpose, usage, and any stability guarantees.
- **R-PUB-006** MAY: Use the `#[non_exhaustive]` attribute on public enums and structs to allow future field additions without breaking changes.

### Verify

```bash
# Count explicit pub markers across public API modules
grep -r 'pub fn\|pub struct\|pub enum\|pub trait' crates/mdtest/src/ | wc -l

# Generate and validate public API documentation
cargo doc --no-deps --package mdtest && echo 'Public API documentation generated'

# Count derive macros on public types
rg '#\[derive\(' crates/mdtest/src/ | grep -E '(Clone|Debug|Default|Deserialize)' | wc -l

# Detect unintended API surface changes (requires cargo-public-api)
cargo public-api --package mdtest
```

**Accept when:**
- All public functions in lib.rs, parser.rs, and matcher.rs have explicit `pub` visibility markers
- Public data structures derive at least one standard trait (Clone, Debug, Default, or Deserialize)
- Cargo doc generates complete API documentation for all public items without warnings
- No unintended API surface expansion is detected by cargo-public-api

<enforcement>
Claude Code MUST NOT skip or defer verification. All public API additions require explicit `pub` visibility markers, appropriate trait derivations, and rustdoc documentation. CI pipeline must run cargo-public-api to detect unintended changes, and code review must verify pub visibility justification before merge.
</enforcement>