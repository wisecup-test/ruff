# Standardize Public API Contracts with Explicit Export Boundaries in Testing Infrastructure: Core Test Execution

These rules are ALWAYS ACTIVE for all public function exports in the mdtest crate testing infrastructure, particularly modules in `crates/mdtest/src/` that expose test execution, parsing, and matching functionality to external consumers and CI systems.

### Rules

- **R-MDTEST-001** MUST: Core test execution functions (run, parse, match_file) MUST maintain stable signatures across minor version releases.
- **R-MDTEST-002** MUST: All public functions in mdtest crate MUST have documented stability guarantees in rustdoc comments.
- **R-MDTEST-003** MUST: Internal utility functions not intended for external consumption MUST use `pub(crate)` visibility or `#[doc(hidden)]` attribute.
- **R-MDTEST-004** SHOULD: Trait-based abstractions for error reporting (write_error, write_inconsistency) SHOULD be implemented to decouple formatting from core logic.
- **R-MDTEST-005** MAY: Experimental APIs MAY be exposed with `unstable_` prefix for early adopter feedback, subject to maintainer approval and documented deprecation timeline.

### Verify

```bash
# Count public functions in core modules
cargo doc --no-deps --open && grep -r 'pub fn' crates/mdtest/src/ | wc -l

# Check for semver violations
cargo semver-checks check-release

# Verify core API functions exist and are documented
rg 'pub fn (run|parse|match_file|configuration)' crates/mdtest/src/

# Audit all pub functions for stability documentation
grep -r '@stability\|#\[doc(hidden)\]\|pub(crate)' crates/mdtest/src/ | wc -l
```

**Accept when:**
- All public functions in mdtest crate have documented stability guarantees in rustdoc comments
- `cargo semver-checks` passes without detecting unintended breaking changes
- Internal utility functions use `pub(crate)` or `#[doc(hidden)]` to prevent external dependency
- Core test execution functions (run, parse, match_file) maintain stable signatures
- No breaking changes to public API surface without major version bump

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline MUST run `cargo semver-checks` on all pull requests. Code review MUST verify stability documentation for new public functions. Pull requests adding `pub` functions without stability docs MUST be blocked until documented. Quarterly API surface audits MUST identify and remediate undocumented public exports.
</enforcement>