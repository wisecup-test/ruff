# Use Cache Layer Pattern for Indexed Access to Parsed Test Blocks: Cached Structures Provide

These rules are ALWAYS ACTIVE for all files in the mdtest crate that implement indexed and keyed access to parsed code blocks, directives, and file structures during test execution, diagnostic matching, and snapshot validation.

### Rules

- **R-CACHE-001** SHOULD: Cached structures SHOULD provide start() offset methods for tracing operations that correlate source positions with diagnostic ranges.
- **R-CACHE-002** MUST: Use .get() methods returning Option types on collections (code_blocks, directives, files) rather than direct indexing to handle missing keys/indices gracefully.
- **R-CACHE-003** SHOULD: Wrap expensive initialization in LazyLock for one-time setup operations such as regex compilation or other deferred initialization patterns.
- **R-CACHE-004** SHOULD: Use HashMap for directive lookups (section.directives.get()) and Vec for indexed collections (code_blocks.get(), files.get()).
- **R-CACHE-005** MUST: Validate indices before cache access and ensure all cache access patterns assume correct collection sizes.

### Verify

```bash
# Count .get() method calls on code_blocks, directives, or files collections
grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files)\.get' | wc -l

# Detect LazyLock usage for deferred initialization
grep -r 'LazyLock' crates/mdtest/src/ | wc -l

# Count start() offset methods available for tracing operations
rg 'fn start\(\)' crates/mdtest/src/ --count
```

**Accept when:**
- At least 5 instances of .get() method calls on code_blocks, directives, or files collections are found
- LazyLock usage is detected in at least one file for deferred initialization
- Multiple start() offset methods are available for tracing operations

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verification commands MUST pass before accepting changes that modify cache layer patterns or indexed access to parsed test blocks.
</enforcement>