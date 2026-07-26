# Use Cache Layer Pattern for Indexed Access to Parsed Test Blocks: Cache Layer Implementations

These rules are ALWAYS ACTIVE for all Rust source files in the mdtest crate that implement indexed and keyed access to parsed code blocks, directives, file structures, and tracing operations.

### Rules

- **R-CACHE-001** SHOULD: Cache layer implementations SHOULD use Rust standard library collections (HashMap, Vec) or specialized indexing structures that provide O(1) or O(log n) access.
- **R-CACHE-002** SHOULD: Use HashMap for directive lookups (section.directives.get()) and Vec for indexed collections (code_blocks.get(), files.get()).
- **R-CACHE-003** SHOULD: Wrap expensive initialization in LazyLock as demonstrated in matcher.rs for regex compilation or other one-time setup.
- **R-CACHE-004** MUST: Ensure all cache access uses .get() methods returning Option types to handle missing keys/indices gracefully rather than direct indexing.
- **R-CACHE-005** SHOULD: Provide start() offset methods on cached structures to support tracing operations that correlate source positions with diagnostic ranges.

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
Claude Code MUST NOT skip or defer verification. All cache layer implementations MUST be verified against these rules before acceptance. Code review checks MUST enforce .get() usage on collections rather than direct indexing. Performance benchmarks MUST demonstrate O(1) or O(log n) access times.
</enforcement>