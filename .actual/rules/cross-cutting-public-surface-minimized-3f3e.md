# Standardize Public API Contracts Using Rust Visibility and Explicit Exports: Public Surface Minimized

These rules are ALWAYS ACTIVE for all modules in the mdtest crate (lib.rs, parser.rs, matcher.rs) and any public-facing functions, data structures, and error reporting interfaces.

### Rules

- **R-API-001** SHOULD: Public API surface SHOULD be minimized to essential functions (run, parse, match_file, configuration) with internal helpers remaining module-private.
- **R-API-002** MUST: Use `pub` only for functions and types that are genuinely part of the external API; prefer `pub(crate)` for cross-module internal APIs.
- **R-API-003** SHOULD: Apply derive macros (Clone, Debug, Default, Deserialize) to public data structures unless custom behavior is required.
- **R-API-004** SHOULD: Group public API exports at the crate root (lib.rs) using `pub use` to create a clean, discoverable interface.
- **R-API-005** MUST: Document all public functions and types with rustdoc comments explaining purpose, usage, and any stability guarantees.
- **R-API-006** MAY: Consider using the `#[non_exhaustive]` attribute on public enums and structs to allow future field additions without breaking changes.

### Verify

```bash
# Count explicit pub markers across mdtest modules
grep -r 'pub fn\|pub struct\|pub enum\|pub trait' crates/mdtest/src/ | wc -l

# Generate public API documentation
cargo doc --no-deps --package mdtest && echo 'Public API documentation generated'

# Count derive macros on public types
rg '#\[derive\(' crates/mdtest/src/ | grep -E '(Clone|Debug|Default|Deserialize)' | wc -l

# Detect unintended API surface changes (requires cargo-public-api)
cargo public-api --package mdtest

# Verify rustdoc generation completes without warnings
cargo doc --no-deps --package mdtest 2>&1 | grep -i 'warning\|error' || echo 'No doc warnings'
```

**Accept when:**
- All public functions in lib.rs, parser.rs, and matcher.rs have explicit `pub` visibility markers
- Public data structures derive at least one standard trait (Clone, Debug, Default, or Deserialize)
- Cargo doc generates complete API documentation for all public items without warnings
- No unintended API surface expansion is detected by cargo-public-api
- All new pub items include rustdoc documentation with purpose and usage examples

<enforcement>
Claude Code MUST NOT skip or defer verification. All public API additions require explicit visibility justification, derive macro review, and rustdoc documentation before acceptance. CI pipeline MUST run cargo-public-api to detect unintended changes, and code review MUST verify pub visibility rationale.
</enforcement>