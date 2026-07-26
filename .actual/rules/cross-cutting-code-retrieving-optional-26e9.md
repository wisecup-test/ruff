# Use .get() Method for Safe Optional Cache Layer Access in Data Modeling: Code Retrieving Optional

These rules are ALWAYS ACTIVE for all Rust code in the mdtest crate that accesses HashMap, BTreeMap, Vec, slice, and similar collection types where key or index presence is not statically guaranteed.

### Rules

- **R-OPTIONAL-001** SHOULD: Code retrieving optional cached data SHOULD explicitly handle the None case with pattern matching, if-let, or combinators (map, and_then, unwrap_or).

### Verify

```bash
# Count direct indexing operations not using .get() and not marked safe
grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -v '.get(' | grep -v '// safe:' | wc -l

# Run clippy indexing_slicing lint
cargo clippy -- -W clippy::indexing_slicing 2>&1 | grep 'crates/mdtest' | wc -l

# Count .get() usage in mdtest modules
rg '\.get\(' crates/mdtest/src/ | wc -l
```

**Accept when:**
- All HashMap, BTreeMap, and Vec access in mdtest modules uses .get() method unless documented as safe with inline comment
- Clippy indexing_slicing lint produces zero warnings for mdtest crate
- Code review checklist includes verification of safe collection access patterns
- Direct indexing violations are either eliminated or explicitly documented with `// safe:` comments explaining why the index/key presence is guaranteed

<enforcement>
Clause Code MUST NOT skip or defer verification. All collection access patterns must be reviewed against R-OPTIONAL-001 before merge. Clippy lint clippy::indexing_slicing must pass with zero warnings in CI.
</enforcement>