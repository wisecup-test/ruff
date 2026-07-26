# Use Cache-Layer Pattern for Indexed Access to Parsed Test Structures: Code Not Use

These rules are ALWAYS ACTIVE for all access to parsed test structures in the mdtest crate, including test_file.code_blocks collections, section.directives and suite.files maps, and regex capture group access.

### Rules

- **R-CACHE-001** MUST_NOT: Code MUST NOT use unwrap() or expect() on .get() results without explicit justification in comments explaining why the index is guaranteed to be valid.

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

# Check for unwrap/expect on .get() without justifying comments
grep -B1 '\.get([^)]*)\.unwrap\|.get([^)]*)\.expect' crates/mdtest/src/ | grep -v '// ' && echo 'Found unwrap/expect without justification' || echo 'All unwrap/expect have justification'
```

**Accept when:**
- All access to code_blocks, directives, and suite.files collections uses .get() methods returning Option
- No unwrap() or expect() calls on .get() results without justifying comments
- Grep commands for direct indexing patterns return no matches in mdtest source files
- Direct indexing exceptions are documented with #[allow(clippy::indexing_slicing)] and explicit bounds-guarantee comments

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All collection access patterns must be reviewed for safe Option-returning .get() usage before code is accepted.
</enforcement>