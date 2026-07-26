# Use .get() Method Pattern for Safe External Data Access in Testing Infrastructure: Code Accessing External

These rules are ALWAYS ACTIVE for all code accessing external data structures (code blocks, directives, file references) in the mdtest testing infrastructure that may be incomplete or missing.

### Rules

- **R-EXT-001** MUST: Code accessing external data via .get() MUST explicitly handle the None case with appropriate error reporting or fallback behavior.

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
- None cases are handled with explicit error reporting or documented fallback behavior
- Exception rationale is documented in code comments where data existence is guaranteed

<enforcement>
Clause Code MUST NOT skip or defer verification of .get() pattern compliance for external data access. All boundary-crossing data access must be reviewed for proper Option handling before merge.
</enforcement>