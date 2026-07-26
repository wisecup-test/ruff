# Standardize Public API Contracts with Explicit Export Boundaries in Testing Infrastructure: Public Contracts Separate

These rules are ALWAYS ACTIVE for all modules in crates/mdtest/src/ with public function exports, test execution APIs consumed by external test runners, parser and matcher interfaces used by CI systems, and configuration and diagnostic reporting functions.

### Rules

- **R-PUB-001** SHOULD: Public API contracts SHOULD separate data access patterns (iterator methods, collection accessors) from core business logic to enable independent evolution.
- **R-PUB-002** MUST: All public functions in mdtest crate MUST have documented stability guarantees in rustdoc comments.
- **R-PUB-003** MUST: Internal utility functions MUST use pub(crate) or #[doc(hidden)] to prevent external dependency.
- **R-PUB-004** SHOULD: Experimental APIs SHOULD be exposed with unstable_ prefix for early adopter feedback (EXC-001).
- **R-PUB-005** MUST: New public functions MUST include stability documentation before merge.
- **R-PUB-006** MUST: Breaking changes to public API surface MUST be accompanied by major version bump.

### Verify

```bash
# Count public functions in core modules
cargo doc --no-deps --open && grep -r 'pub fn' crates/mdtest/src/ | wc -l

# Check for semver violations
cargo semver-checks check-release

# Verify core API functions are present and documented
rg 'pub fn (run|parse|match_file|configuration)' crates/mdtest/src/

# Audit all pub functions for stability documentation
grep -r '#\[doc' crates/mdtest/src/ | grep -E '(stability|unstable)'
```

**Accept when:**
- All public functions in mdtest crate have documented stability guarantees in rustdoc comments
- cargo semver-checks passes without detecting unintended breaking changes
- Internal utility functions use pub(crate) or #[doc(hidden)] to prevent external dependency
- Code review checklist confirms stability documentation for new public functions
- Automated rustdoc generation verifies all pub items have documentation

<enforcement>
Claude Code MUST NOT skip or defer verification. CI build MUST fail if cargo semver-checks detects breaking changes without major version bump. Pull requests adding pub functions without stability docs MUST be blocked until documented. Quarterly API surface audits MUST identify and remediate undocumented public exports.
</enforcement>