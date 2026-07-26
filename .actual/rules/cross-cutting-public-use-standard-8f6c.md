# Standardize Public API Contracts Using Rust Visibility and Explicit Exports: Public Use Standard

These rules are ALWAYS ACTIVE for all public-facing modules in the mdtest crate (lib.rs, parser.rs, matcher.rs) and any public functions, types, and data structures exposed through the crate's public API.

### Rules

- **R-PUB-001** SHOULD: Public APIs SHOULD use standard library types (std::borrow::Cow, std::ops::Range) and established ecosystem types (camino::Utf8Path, serde::Deserialize) for interoperability.
- **R-PUB-002** MUST: Use explicit `pub` visibility markers only for functions and types that are genuinely part of the external API; prefer `pub(crate)` for cross-module internal APIs.
- **R-PUB-003** SHOULD: Apply derive macros (Clone, Debug, Default, Deserialize) to public data structures unless custom behavior is required, documenting any manual implementations.
- **R-PUB-004** SHOULD: Group public API exports at the crate root (lib.rs) using `pub use` to create a clean, discoverable interface.
- **R-PUB-005** MUST: Document all public functions and types with rustdoc comments explaining purpose, usage, and any stability guarantees.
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
- CI pipeline runs cargo-public-api to detect unintended API surface changes
- Code review checklist includes verification of pub visibility justification
- Automated rustdoc generation in CI succeeds without missing documentation warnings

<enforcement>
Claude Code MUST NOT skip or defer verification. All public API additions require explicit visibility justification, trait derivation review, and rustdoc documentation. CI build MUST fail if public API changes are detected without corresponding version bump or if public items lack documentation.
</enforcement>