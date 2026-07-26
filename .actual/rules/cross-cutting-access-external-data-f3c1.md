# Use .get() Method Pattern for Safe External Data Access in Testing Infrastructure: Access External Data

These rules are ALWAYS ACTIVE for all code accessing external data collections (code blocks, directives, file references) in the mdtest testing infrastructure, particularly at boundaries where parsed markdown, user configuration, or test file references are consumed.

### Rules

- **R-SAFE-001** MUST: All access to external data collections (code blocks, directives, files) MUST use the .get() method pattern that returns Option types rather than direct indexing.

### Verify

```bash
# Count .get() usage on external data collections
grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files)' | wc -l

# Verify no unwrap() or expect() calls on external data collection access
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
Clause Code MUST NOT skip or defer verification of .get() pattern compliance for external data access. All boundary-crossing data access must be validated before acceptance.
</enforcement>