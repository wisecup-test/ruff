# Use .get() Method Pattern for Safe External Data Access in Testing Infrastructure: External Data Access

These rules are ALWAYS ACTIVE for all code accessing external data structures in the mdtest testing infrastructure, including code block access by index, directive lookup by key, file reference access by index, diagnostic filtering operations, and snapshot validation.

### Rules

- **R-EXT-001** MUST NOT: External data access MUST NOT use unwrap(), expect(), or direct indexing operators that can panic on missing data.

### Verify

```bash
# Count .get() usage on external data structures
grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files)' | wc -l

# Verify no unwrap() or expect() on external data access
! grep -r 'unwrap()\|expect(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files)'

# Check clippy indexing_slicing warnings
cargo clippy -- -W clippy::indexing_slicing 2>&1 | grep -c 'crates/mdtest/src/'
```

**Accept when:**
- All external data collection access (code_blocks, directives, files) uses .get() method returning Option
- No unwrap() or expect() calls exist on external data collection access results
- Clippy indexing_slicing warnings are zero for mdtest crate source files
- Exception rationale is documented in code comments explaining why data existence is guaranteed
- Test coverage demonstrates the guarantee holds under all execution paths

<enforcement>
Clause Code MUST NOT skip or defer verification of external data access patterns. All boundary-crossing data access must use .get() or equivalent safe access methods. Violations must be caught during code review and CI checks before merge.
</enforcement>