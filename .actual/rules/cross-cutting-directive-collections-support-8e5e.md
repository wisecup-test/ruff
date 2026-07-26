# Use Cache Layer Pattern for Indexed Access to Parsed Test Blocks: Directive Collections Support

These rules are ALWAYS ACTIVE for all Rust source files in the mdtest crate that implement or consume parsed test block structures, directive collections, and indexed file access patterns.

### Rules

- **R-CACHE-001** MUST: Directive collections MUST support keyed access via .get() methods for directive-based lookups (e.g., section.directives.get(MdtestDirective::ExpectPanic)).
- **R-CACHE-002** MUST: Use HashMap for directive lookups and Vec for indexed collections to enable O(1) or O(log n) access patterns.
- **R-CACHE-003** MUST: All cache access MUST use .get() methods returning Option types rather than direct indexing to handle missing keys/indices gracefully.
- **R-CACHE-004** SHOULD: Wrap expensive initialization in LazyLock as demonstrated in matcher.rs for regex compilation or other one-time setup operations.
- **R-CACHE-005** SHOULD: Provide start() offset methods on cached structures to support tracing operations that correlate source positions with diagnostic ranges.
- **R-CACHE-006** MUST: Validate indices before access and document that mdtest assumes immutable test files during execution.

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
Claude Code MUST NOT skip or defer verification. All three verification commands MUST pass before accepting code that modifies cache layer patterns or collection access methods.
</enforcement>