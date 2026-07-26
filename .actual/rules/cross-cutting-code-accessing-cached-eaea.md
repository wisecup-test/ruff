# Use Cache-Layer Pattern for Indexed Access to Parsed Test Structures: Code Accessing Cached

These rules are ALWAYS ACTIVE for all code accessing cached test structures, including test_file.code_blocks collections, section.directives and suite.files maps, parsed test structure collections indexed by position or key, and regex capture group access.

### Rules

- **R-CACHE-001** MUST: Code accessing cached test structures MUST handle None cases explicitly through pattern matching, unwrap_or, or early returns.

### Verify

```bash
# Check for direct indexing patterns that bypass .get() safety
grep -r '\.code_blocks\[' crates/mdtest/src/ && echo 'Found direct indexing on code_blocks' || echo 'No direct indexing on code_blocks found'
grep -r '\.directives\[' crates/mdtest/src/ && echo 'Found direct indexing on directives' || echo 'No direct indexing on directives found'
grep -r '\.files\[' crates/mdtest/src/ && echo 'Found direct indexing on files' || echo 'No direct indexing on files found'

# Count safe .get() access patterns
rg '\.get\([^)]+\)' crates/mdtest/src/ | wc -l
```

**Accept when:**
- All access to code_blocks, directives, and suite.files collections uses .get() methods returning Option
- No unwrap() or expect() calls on .get() results without justifying comments
- Grep commands for direct indexing patterns return no matches in mdtest source files
- Regex capture group access via caps.get(0) in matcher.rs uses safe Option handling

<enforcement>
Clause R-CACHE-001 verification is mandatory. Code review MUST block merge if unsafe direct indexing patterns are introduced without documented exception (EXC-001: Index validity guaranteed by immediately preceding length check or iterator bounds). CI pipeline MUST fail if direct indexing patterns are detected in new code to mdtest crate.
</enforcement>