# Use .get() Method for Safe Optional Cache Layer Access in Data Modeling: Access Vec Slice

These rules are ALWAYS ACTIVE for all Vec, slice, HashMap, BTreeMap, and similar collection access operations in the mdtest crate where index or key bounds are not statically guaranteed.

### Rules

- **R-SAFE-VEC-001** MUST: All access to Vec or slice elements by index where the index may be out of bounds MUST use .get() to return Option<&T> instead of direct indexing (e.g., vec[idx]).
- **R-SAFE-VEC-002** MUST: All HashMap and BTreeMap access where keys may be absent MUST use .get(&key) to return Option<&V> instead of direct indexing (e.g., map[key]).
- **R-SAFE-VEC-003** MUST: Regex capture group access MUST use .get(n) to safely retrieve optional capture groups instead of assuming presence.
- **R-SAFE-VEC-004** SHOULD: Use pattern matching (if let Some(value) = collection.get(key)) for simple presence checks rather than deeply nested Option combinators.
- **R-SAFE-VEC-005** SHOULD: Prefer early returns with if-let or match for complex optional data handling logic to maintain code clarity.
- **R-SAFE-VEC-006** MAY: Use Option combinators (.map(), .and_then(), .unwrap_or()) for simple transformations and default value handling.
- **R-SAFE-VEC-007** MUST: Direct indexing is permitted only when accompanied by an inline comment documenting the invariant guaranteeing index/key presence (e.g., // safe: index guaranteed by prior bounds check).

### Verify

```bash
# Count direct indexing operations not using .get() and not documented as safe
grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -v '.get(' | grep -v '// safe:' | wc -l

# Run clippy indexing_slicing lint to detect unsafe collection access
cargo clippy -- -W clippy::indexing_slicing 2>&1 | grep 'crates/mdtest' | wc -l

# Count total .get() usage to verify adoption
rg '\.get\(' crates/mdtest/src/ | wc -l
```

**Accept when:**
- All HashMap, BTreeMap, and Vec access in mdtest modules uses .get() method unless documented as safe with an inline comment
- Clippy indexing_slicing lint produces zero warnings for mdtest crate
- Direct indexing grep command returns 0 results (excluding documented safe cases)
- Code review checklist includes verification of safe collection access patterns

<enforcement>
Clause Code MUST NOT skip or defer verification. All collection access must be validated against R-SAFE-VEC-001 through R-SAFE-VEC-007 before code is approved. Clippy lint clippy::indexing_slicing MUST be enabled in CI with deny-level warnings.
</enforcement>