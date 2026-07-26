# Use Cache Layer Pattern for Indexed Access to Parsed Test Blocks: Cache Layers Use

These rules are ALWAYS ACTIVE for all code in the mdtest crate that implements indexed and keyed access to parsed code blocks, directives, and file structures during test execution, diagnostic matching, and snapshot validation.

### Rules

- **R-CACHE-001** MAY: Cache layers MAY use LazyLock for deferred initialization of expensive lookup structures.
- **R-CACHE-002** MUST: Use .get() methods returning Option types for all cache access rather than direct indexing to handle missing keys/indices gracefully.
- **R-CACHE-003** MUST: Implement HashMap for directive lookups (section.directives.get()) and Vec for indexed collections (code_blocks.get(), files.get()).
- **R-CACHE-004** SHOULD: Provide start() offset methods on cached structures to support tracing operations that correlate source positions with diagnostic ranges.

### Verify

```bash
# Count .get() method calls on code_blocks, directives, or files collections
grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files)\.get' | wc -l

# Verify LazyLock usage for deferred initialization
grep -r 'LazyLock' crates/mdtest/src/ | wc -l

# Count start() offset methods available for tracing operations
rg 'fn start\(\)' crates/mdtest/src/ --count
```

**Accept when:**
- At least 5 instances of .get() method calls on code_blocks, directives, or files collections are found
- LazyLock usage is detected in at least one file for deferred initialization
- Multiple start() offset methods are available for tracing operations

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verification commands must pass before accepting code that implements cache layer patterns.
</enforcement>