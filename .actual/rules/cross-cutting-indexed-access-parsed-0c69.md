# Use Cache-Layer Pattern for Indexed Access to Parsed Test Structures: Indexed Access Parsed

These rules are ALWAYS ACTIVE for all indexed access to parsed test structures (code_blocks, directives, suite files) in the mdtest crate and related test processing code.

### Rules

- **R-CACHE-001** MUST: All indexed access to parsed test structures (code_blocks, directives, suite files) MUST use .get() methods that return Option types rather than direct indexing operators.

### Verify

```bash
# Check for direct indexing on code_blocks
grep -r '\.code_blocks\[' crates/mdtest/src/ && echo 'Found direct indexing on code_blocks' || echo 'No direct indexing on code_blocks found'

# Check for direct indexing on directives
grep -r '\.directives\[' crates/mdtest/src/ && echo 'Found direct indexing on directives' || echo 'No direct indexing on directives found'

# Check for direct indexing on suite.files
grep -r '\.files\[' crates/mdtest/src/ && echo 'Found direct indexing on files' || echo 'No direct indexing on files found'

# Count .get() usage patterns
rg '\.get\([^)]+\)' crates/mdtest/src/ | wc -l
```

**Accept when:**
- All access to code_blocks, directives, and suite.files collections uses .get() methods returning Option
- No unwrap() or expect() calls on .get() results without justifying comments
- Grep commands for direct indexing patterns return no matches in mdtest source files
- Exceptions are documented with #[allow(clippy::indexing_slicing)] and explicit bounds-guarantee comments

<enforcement>
Clause Code MUST NOT skip or defer verification of this rule. Direct indexing violations MUST be caught during code review and CI pipeline checks.
</enforcement>