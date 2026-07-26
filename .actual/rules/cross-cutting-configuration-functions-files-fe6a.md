# Standardize Public API Contracts with Explicit Export Boundaries in Testing Infrastructure: Configuration Functions Files

These rules are ALWAYS ACTIVE for all public function exports in the mdtest crate testing infrastructure modules (lib.rs, parser.rs, matcher.rs) and their integration with external test runners and CI systems.

### Rules

- **R-API-001** SHOULD: Configuration functions (files, configuration, should_expect_panic) SHOULD expose immutable views rather than mutable internal state.
- **R-API-002** MUST: All public functions in mdtest crate MUST have documented stability guarantees in rustdoc comments.
- **R-API-003** MUST: Internal utility functions not intended for external consumption MUST use pub(crate) visibility or #[doc(hidden)] attribute.
- **R-API-004** SHOULD: Trait-based abstractions SHOULD be implemented for write_error and write_inconsistency to decouple formatting from logic.
- **R-API-005** MAY: Experimental APIs MAY be exposed with unstable_ prefix for early adopter feedback (EXC-001).

### Verify

```bash
# Count public functions in core modules
cargo doc --no-deps --open && grep -r 'pub fn' crates/mdtest/src/ | wc -l

# Check for semver violations
cargo semver-checks check-release

# Verify core API functions are documented
rg 'pub fn (run|parse|match_file|configuration)' crates/mdtest/src/

# Audit all pub items have documentation
cargo doc --no-deps 2>&1 | grep -i 'missing docs'
```

**Accept when:**
- All public functions in mdtest crate have documented stability guarantees in rustdoc comments
- cargo semver-checks passes without detecting unintended breaking changes
- Internal utility functions use pub(crate) or #[doc(hidden)] to prevent external dependency
- No missing documentation warnings appear in cargo doc output
- Configuration functions expose only immutable views of internal state

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules are mandatory for pull requests modifying public API surface in mdtest crate. CI pipeline MUST run cargo semver-checks on every commit. Code review MUST verify stability documentation before merging new public functions.
</enforcement>