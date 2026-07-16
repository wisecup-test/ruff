# Standardize Test Function Naming with Async Framework Prefixes: Test Functions That

These rules are ALWAYS ACTIVE for test functions in linter resource directories (e.g., `resources/test/fixtures/`) that validate async framework behavior (trio, anyio) and web framework parameter patterns (fastapi).

### Rules

- **R-ASYNC-001** MUST: Test functions that validate async/await behavior MUST be declared with `async def` when testing async frameworks (trio, anyio).
- **R-ASYNC-002** MUST: Test functions in linter fixture directories MUST include framework identifiers (trio, anyio, fastapi) or descriptive scenario tokens (ellipsis, simple) in their names.
- **R-ASYNC-003** MUST: Async framework validation tests MUST include the framework name in the function identifier following the pattern `test_{framework}_{scenario}` or `test_{feature}_{parameter_type}`.
- **R-ASYNC-004** SHOULD: Test function names SHOULD use snake_case convention with tokens ordered as `test_{framework}_{scenario}` or `test_{feature}_{parameter_type}`, prioritizing clarity over brevity.
- **R-ASYNC-005** SHOULD: Synchronous tests validating async-related linting rules SHOULD use `def` (not `async def`) even when testing async framework behavior.

### Verify

```bash
# Count test functions with framework identifiers in fixture directories
grep -r 'def test_' crates/ruff_linter/resources/test/fixtures/ | grep -E '(trio|anyio|fastapi)' | wc -l

# Find async test functions in fixture directories
find crates/ruff_linter/resources/test/fixtures/ -name '*.py' -exec grep -l 'async def test_' {} \;

# Identify test functions missing framework identifiers (potential violations)
grep -r 'def test_' crates/ruff_linter/resources/test/fixtures/ | grep -v -E '(trio|anyio|fastapi|ellipsis|simple)' | head -20
```

**Accept when:**
- Test functions in linter fixture directories include framework identifiers (trio, anyio, fastapi) or descriptive scenario tokens (ellipsis, simple) in their names.
- Async framework validation tests are declared with `async def` and include the framework name in the function identifier.
- Test function names follow snake_case convention with tokens ordered as `test_{framework}_{scenario}` or `test_{feature}_{parameter_type}`.
- Synchronous tests use `def` even when testing async-related linting rules.

<enforcement>
Claude Code MUST NOT skip or defer verification of test function naming patterns in linter fixture directories. All new test fixtures MUST conform to the naming convention before acceptance.
</enforcement>