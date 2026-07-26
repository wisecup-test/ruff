# Standardize Public API Contracts Using Rust Visibility and Explicit Exports: Public Data Structures

These rules are ALWAYS ACTIVE for all public data structures, functions, and types in the mdtest crate (lib.rs, parser.rs, matcher.rs) and any modules exposing external APIs.

### Rules

- **R-PUB-001** MUST: Public data structures MUST derive standard traits (Clone, Debug, Default, Deserialize) where semantically appropriate to ensure consistent API behavior.
- **R-PUB-002** MUST: Use `pub` only for functions and types that are genuinely part of the external API; prefer `pub(crate)` for cross-module internal APIs.
- **R-PUB-003** MUST: All public functions and types MUST have explicit `pub` visibility markers.
- **R-PUB-004** SHOULD: Group public API exports at the crate root (lib.rs) using `pub use` to create a clean, discoverable interface.
- **R-PUB-005** SHOULD: Document all public functions and types with rustdoc comments explaining purpose, usage, and any stability guarantees.
- **R-PUB-006** MAY: Consider using the `#[non_exhaustive]` attribute on public enums and structs to allow future field additions without breaking changes.

### Verify

```bash
# Count public function and type declarations
grep -r 'pub fn\|pub struct\|pub enum\|pub trait' crates/mdtest/src/ | wc -l

# Generate and verify public API documentation
cargo doc --no-deps --package mdtest && echo 'Public API documentation generated'

# Count derive macros on public types
rg '#\[derive\(' crates/mdtest/src/ | grep -E '(Clone|Debug|Default|Deserialize)' | wc -l
```

**Accept when:**
- All public functions in lib.rs, parser.rs, and matcher.rs have explicit `pub` visibility markers
- Public data structures derive at least one standard trait (Clone, Debug, Default, or Deserialize)
- Cargo doc generates complete API documentation for all public items without warnings
- No public API surface changes are detected without corresponding version bump

<enforcement>
Claude Code MUST NOT skip or defer verification. All public data structures MUST be reviewed for proper visibility markers and trait derivations before code is accepted.
</enforcement>