# Use Cache-Layer Pattern for Indexed Access to Parsed Test Structures: Error Messages Missing

These rules are ALWAYS ACTIVE for all indexed access to parsed test structures in the mdtest crate, including code_blocks collections, directives maps, suite.files collections, and regex capture group access.

### Rules

- **R-CACHE-001** SHOULD: Error messages for missing cached elements SHOULD include context about which file, block, or directive was being accessed.

### Verify

```bash
# Check for direct indexing patterns that bypass .get() safety
grep -r '\.code_blocks\[' crates/mdtest/src/ && echo 'Found direct indexing on code_blocks' || echo 'No direct indexing on code_blocks found'
grep -r '\.directives\[' crates/mdtest/src/ && echo 'Found direct indexing on directives' || echo 'No direct indexing on directives found'
grep -r '\.files\[' crates/mdtest/src/ && echo 'Found direct indexing on files' || echo 'No direct indexing on files found'

# Count .get() usage patterns for safe access
rg '\.get\([^)]+\)' crates/mdtest/src/ | wc -l

# Verify error messages include context when handling None from .get()
grep -r 'tracing::warn\|tracing::error' crates/mdtest/src/ | grep -E 'code_blocks|directives|files|capture' || echo 'Consider adding contextual error logging'
```

**Accept when:**
- All access to code_blocks, directives, and suite.files collections uses .get() methods returning Option
- No unwrap() or expect() calls on .get() results without justifying comments
- Grep commands for direct indexing patterns (code_blocks[, directives[, files[) return no matches in mdtest source files
- Error messages for missing elements include context about which file, block, or directive was being accessed
- Tracing calls (warn/error) are present when None is unexpected to aid debugging

<enforcement>
Claude Code MUST NOT skip or defer verification. All indexed access to parsed test structures must use safe .get() patterns with contextual error messages before code is considered compliant.
</enforcement>