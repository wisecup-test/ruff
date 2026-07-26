# Standardize Public API Contracts with Explicit Export Boundaries in Testing Infrastructure: Error Reporting Functions

These rules are ALWAYS ACTIVE for all public function exports in the mdtest crate, particularly error reporting functions (write_error, write_inconsistency) and core test execution APIs (run, parse, match_file, configuration) that form the stable public contract.

### Rules

- **R-API-001** SHOULD: Error reporting functions (write_error, write_inconsistency) SHOULD use trait-based abstractions to decouple output formatting from core logic.
- **R-API-002** MUST: All public functions in mdtest crate MUST have documented stability guarantees in rustdoc comments.
- **R-API-003** MUST: Internal utility functions not intended for external consumption MUST use pub(crate) visibility or #[doc(hidden)] attribute.
- **R-API-004** SHOULD: New public functions SHOULD be classified as either stable-contract or internal-utility during code review.
- **R-API-005** MAY: Experimental APIs MAY be exposed with unstable_ prefix for early adopter feedback, subject to maintainer approval and documented deprecation timeline.

### Verify

```bash
# Count public functions in mdtest modules
cargo doc --no-deps --open && grep -r 'pub fn' crates/mdtest/src/ | wc -l

# Check for semver violations
cargo semver-checks check-release

# Verify core API functions are present and documented
rg 'pub fn (run|parse|match_file|configuration)' crates/mdtest/src/

# Audit public exports for stability documentation
grep -r '#\[doc' crates/mdtest/src/ | grep -E '(pub fn|pub struct|pub enum)'
```

**Accept when:**
- All public functions in mdtest crate have documented stability guarantees in rustdoc comments
- cargo semver-checks passes without detecting unintended breaking changes
- Internal utility functions use pub(crate) or #[doc(hidden)] to prevent external dependency
- Error reporting functions (write_error, write_inconsistency) implement trait-based abstractions for output formatting
- Code review checklist confirms stability documentation for all new public functions

<enforcement>
Claude Code MUST NOT skip or defer verification. Pull requests adding pub functions without stability docs MUST be blocked until documented. cargo semver-checks MUST pass in CI pipeline on all pull requests. Quarterly API surface audits MUST identify and remediate undocumented public exports.
</enforcement>