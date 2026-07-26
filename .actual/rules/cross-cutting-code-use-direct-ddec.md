# Use .get() Method for Safe Optional Cache Layer Access in Data Modeling: Code Use Direct

These rules are ALWAYS ACTIVE for all HashMap, BTreeMap, Vec, slice, and optional data structure access patterns in the mdtest crate and related data modeling layers.

### Rules

- **R-SAFE-001** MUST: Use `.get()` method for HashMap, BTreeMap, and similar associative collection access instead of direct indexing (e.g., `map[key]`).
- **R-SAFE-002** MUST: Use `.get()` method for Vec and slice indexing operations when bounds are not statically guaranteed (e.g., `vec.get(idx)` instead of `vec[idx]`).
- **R-SAFE-003** MUST: Handle the `Option<T>` result returned by `.get()` explicitly using pattern matching, combinators, or early returns.
- **R-SAFE-004** MAY: Use direct indexing only when the index or key is guaranteed to exist by prior validation or construction invariants, and document this guarantee with an inline comment (e.g., `// safe: index guaranteed by prior bounds check`).
- **R-SAFE-005** SHOULD: Prefer early returns with `if let Some(value) = collection.get(key)` for simple presence checks over deeply nested Option combinators.
- **R-SAFE-006** SHOULD: Use Option combinators (`.map()`, `.and_then()`, `.unwrap_or()`) for transformations and defaults when appropriate.
- **R-SAFE-007** MUST: Log or emit warnings when unexpected `None` values are encountered in critical data access paths.

### Verify

```bash
# Count direct indexing operations not using .get() and not marked as safe
grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -v '.get(' | grep -v '// safe:' | wc -l

# Run clippy with indexing_slicing lint enabled
cargo clippy -- -W clippy::indexing_slicing 2>&1 | grep 'crates/mdtest' | wc -l

# Count total .get() usage in mdtest modules
rg '\.get\(' crates/mdtest/src/ | wc -l
```

**Accept when:**
- All HashMap, BTreeMap, and Vec access in mdtest modules uses `.get()` method unless documented as safe with an inline comment
- Clippy indexing_slicing lint produces zero warnings for mdtest crate
- Code review checklist includes verification of safe collection access patterns
- Directive lookups, file references, code block retrieval, and regex capture group access all use `.get()` pattern

<enforcement>
Clause MUST NOT skip or defer verification. All direct indexing violations must be resolved or explicitly documented as safe before code review approval. CI pipeline must fail on clippy::indexing_slicing warnings.
</enforcement>