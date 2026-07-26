# Standardize Public API Contracts with Explicit Export Boundaries in Testing Infrastructure: Public Functions Testing

These rules are ALWAYS ACTIVE for all public functions in testing infrastructure modules (lib.rs, parser.rs, matcher.rs) within crates/mdtest/src/ that expose test execution APIs, parser and matcher interfaces, and configuration functions consumed by external test runners and CI systems.

### Rules

- **R-PUBAPI-001** MUST: All public functions in testing infrastructure modules (lib.rs, parser.rs, matcher.rs) MUST be explicitly marked with pub visibility and documented with stability guarantees in rustdoc comments.
- **R-PUBAPI-002** MUST: Internal utility functions not intended for external consumption MUST use pub(crate) visibility or #[doc(hidden)] attribute to prevent external dependency.
- **R-PUBAPI-003** MUST: All public APIs MUST include @stability annotations in rustdoc comments documenting their stability guarantees.
- **R-PUBAPI-004** SHOULD: Trait-based abstractions for error reporting (write_error, write_inconsistency) SHOULD be implemented to decouple formatting from core logic.
- **R-PUBAPI-005** MAY: Experimental APIs MAY be exposed with unstable_ prefix for early adopter feedback, subject to maintainer approval and documented deprecation timeline.

### Verify

```bash
# Count public functions in mdtest crate
cargo doc --no-deps --open && grep -r 'pub fn' crates/mdtest/src/ | wc -l

# Check for semver violations
cargo semver-checks check-release

# Verify core public functions are documented
rg 'pub fn (run|parse|match_file|configuration)' crates/mdtest/src/

# Verify all pub items have documentation
cargo doc --no-deps 2>&1 | grep -i 'missing documentation'
```

**Accept when:**
- All public functions in mdtest crate have documented stability guarantees in rustdoc comments
- cargo semver-checks passes without detecting unintended breaking changes
- Internal utility functions use pub(crate) or #[doc(hidden)] to prevent external dependency
- No missing documentation warnings appear in cargo doc output
- Core public functions (run, parse, match_file, configuration) are explicitly documented with stability annotations

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for pull requests modifying public API surface in crates/mdtest/src/. Violations block merge until remediated. Quarterly API surface audits are required to identify and remediate undocumented public exports.
</enforcement>