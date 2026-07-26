# Standardize Public API Contracts Using Rust Visibility and Explicit Exports: Internal Implementation Details

These rules are ALWAYS ACTIVE for all modules in the mdtest crate (lib.rs, parser.rs, matcher.rs) and any public-facing functions for test execution, parsing, and matching.

### Rules

- **R-API-001** MUST: Use explicit `pub` visibility markers on all functions and types that are genuinely part of the external API.
- **R-API-002** MUST: Prefer `pub(crate)` for cross-module internal APIs rather than exposing them publicly.
- **R-API-003** SHOULD: Apply derive macros (Clone, Debug, Default, Deserialize) to public data structures unless custom behavior is required.
- **R-API-004** SHOULD: Group public API exports at the crate root (lib.rs) using `pub use` to create a clean, discoverable interface.
- **R-API-005** SHOULD: Document all public functions and types with rustdoc comments explaining purpose, usage, and any stability guarantees.
- **R-API-006** SHOULD: Consider using the `#[non_exhaustive]` attribute on public enums and structs to allow future field additions without breaking changes.
- **R-API-007** MAY: Internal implementation details (backtick_offsets, token_range calculations) MAY remain private unless required for advanced use cases.

### Verify

```bash
# Count explicit pub markers across mdtest modules
grep -r 'pub fn\|pub struct\|pub enum\|pub trait' crates/mdtest/src/ | wc -l

# Generate public API documentation
cargo doc --no-deps --package mdtest && echo 'Public API documentation generated'

# Count derive macros on public types
rg '#\[derive\(' crates/mdtest/src/ | grep -E '(Clone|Debug|Default|Deserialize)' | wc -l

# Detect unintended API surface changes
cargo public-api --package mdtest
```

**Accept when:**
- All public functions in lib.rs, parser.rs, and matcher.rs have explicit `pub` visibility markers
- Public data structures derive at least one standard trait (Clone, Debug, Default, or Deserialize)
- Cargo doc generates complete API documentation for all public items without warnings
- No unintended public API surface changes are detected by cargo-public-api

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline MUST run cargo-public-api to detect unintended API surface changes. Code review MUST include verification of pub visibility justification. Automated rustdoc generation in CI MUST fail on missing documentation for public items. CI build MUST fail if public API changes are detected without corresponding version bump.
</enforcement>