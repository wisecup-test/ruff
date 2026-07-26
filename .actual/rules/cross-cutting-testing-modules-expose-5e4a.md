# Standardize Public API Contracts with Explicit Export Boundaries in Testing Infrastructure: Testing Modules Expose

These rules are ALWAYS ACTIVE for all modules in `crates/mdtest/src/` with public function exports, test execution APIs consumed by external test runners, parser and matcher interfaces used by CI systems, and configuration and diagnostic reporting functions.

### Rules

- **R-API-001** MUST: Audit all `pub fn` declarations in lib.rs, parser.rs, and matcher.rs to classify as stable-contract versus internal-utility.
- **R-API-002** MUST: Apply `pub(crate)` visibility or `#[doc(hidden)]` to internal utility functions not intended for external consumption.
- **R-API-003** MUST: Document stability guarantees in rustdoc comments for all public APIs using stability annotations.
- **R-API-004** MUST: Implement trait-based abstractions for `write_error` and `write_inconsistency` to decouple formatting from logic.
- **R-API-005** MUST: Add cargo-semver-checks to CI pipeline to detect unintended breaking changes to public API surface.
- **R-API-006** MAY: Testing modules MAY expose additional utility functions (to_code_block_backtick_offsets, new, push) if they provide value to external test harnesses.
- **R-API-007** MAY: Experimental APIs may be exposed with `unstable_` prefix for early adopter feedback, subject to maintainer approval and documented deprecation timeline.

### Verify

```bash
# Count public functions in mdtest crate
cargo doc --no-deps --open && grep -r 'pub fn' crates/mdtest/src/ | wc -l

# Check for semver violations
cargo semver-checks check-release

# Verify core public API functions are documented
rg 'pub fn (run|parse|match_file|configuration)' crates/mdtest/src/

# Verify all pub items have documentation
cargo doc --no-deps 2>&1 | grep -i 'missing docs'
```

**Accept when:**
- All public functions in mdtest crate have documented stability guarantees in rustdoc comments
- cargo semver-checks passes without detecting unintended breaking changes
- Internal utility functions use `pub(crate)` or `#[doc(hidden)]` to prevent external dependency
- No missing documentation warnings appear in cargo doc output
- Core public API functions (run, parse, match_file, configuration) are explicitly verified as documented

<enforcement>
Claude Code MUST NOT skip or defer verification. CI build MUST fail if cargo semver-checks detects breaking changes without major version bump. Pull requests adding pub functions without stability docs MUST be blocked until documented. Quarterly API surface audits MUST identify and remediate undocumented public exports.
</enforcement>