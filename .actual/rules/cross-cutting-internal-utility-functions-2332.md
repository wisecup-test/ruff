# Standardize Public API Contracts with Explicit Export Boundaries in Testing Infrastructure: Internal Utility Functions

These rules are ALWAYS ACTIVE for all public function exports in the mdtest crate (crates/mdtest/src/) and any testing infrastructure modules that expose APIs to external test runners, CI systems, or downstream consumers.

### Rules

- **R-API-001** MUST_NOT: Internal utility functions (offset calculations, backtrace handling, directive processing) MUST_NOT be exposed in the public API surface without explicit `pub` markers and stability documentation.
- **R-API-002** MUST: All public functions in mdtest crate modules (lib.rs, parser.rs, matcher.rs) MUST have documented stability guarantees in rustdoc comments.
- **R-API-003** MUST: Internal utilities not intended for external consumption MUST use `pub(crate)` visibility or `#[doc(hidden)]` attribute.
- **R-API-004** SHOULD: Trait-based abstractions for error reporting (write_error, write_inconsistency) SHOULD be implemented to decouple formatting from core logic.
- **R-API-005** MAY: Experimental APIs MAY be exposed with `unstable_` prefix for early adopter feedback, subject to maintainer approval and documented deprecation timeline.

### Verify

```bash
# Count public functions to establish baseline
cargo doc --no-deps --open && grep -r 'pub fn' crates/mdtest/src/ | wc -l

# Check for unintended breaking changes
cargo semver-checks check-release

# Verify core public API functions are documented
rg 'pub fn (run|parse|match_file|configuration)' crates/mdtest/src/

# Audit all pub items have documentation
cargo doc --no-deps 2>&1 | grep -i 'missing docs'
```

**Accept when:**
- All public functions in mdtest crate have documented stability guarantees in rustdoc comments
- `cargo semver-checks` passes without detecting unintended breaking changes
- Internal utility functions use `pub(crate)` or `#[doc(hidden)]` to prevent external dependency
- No public functions lack documentation (cargo doc produces no missing-docs warnings)
- Core API functions (run, parse, match_file, configuration) are explicitly documented as stable or experimental

<enforcement>
Claude Code MUST NOT skip or defer verification. All public API exports MUST be audited for stability documentation before merging. CI pipeline MUST run cargo semver-checks on pull requests and fail the build if breaking changes are detected without major version bump.
</enforcement>