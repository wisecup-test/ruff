# Standardize Test Framework Function Naming with test_ Prefix: Test Functions Follow

These rules are ALWAYS ACTIVE for all test functions in dedicated test directories and test fixture files intended for automated test discovery and execution.

### Rules

- **R-TEST-001** SHOULD: Test functions SHOULD follow the pattern `test_<component>_<scenario>` or `test_<behavior>` for clarity and consistency across all testing frameworks.
- **R-TEST-002** MUST: All test functions intended for automated discovery MUST use the `test_` prefix in their function name (both `def test_*` and `async def test_*` forms).
- **R-TEST-003** MUST: Helper functions within test modules MUST use non-test naming patterns (underscore prefix `_helper_function` or clear helper names) to prevent accidental test discovery.
- **R-TEST-004** SHOULD: Framework-specific fixture functions decorated with `@pytest.fixture` or similar decorators SHOULD be documented in test module docstrings to clarify their relationship to test execution.
- **R-TEST-005** MAY: Fixture functions decorated with `@pytest.fixture`, `@task`, `@app.get`, or similar framework-specific decorators MAY be exempted from the `test_` prefix requirement when they provide test dependencies rather than execute tests.

### Verify

```bash
# Count test functions with test_ prefix
grep -r 'def test_' tests/ resources/test/fixtures/ | wc -l

# Count async test functions with test_ prefix
grep -r 'async def test_' tests/ resources/test/fixtures/ | wc -l

# Find test files that lack any test_ functions (excluding __init__.py)
find tests/ resources/test/fixtures/ -name '*.py' -exec grep -L 'def test_\|async def test_' {} \; | grep -v __init__.py
```

**Accept when:**
- All test functions intended for automated discovery use the `test_` prefix in their function name
- Test discovery tools successfully identify and execute all test cases without manual configuration
- Helper functions within test modules use non-test naming patterns (underscore prefix or clear helper names) to avoid accidental discovery
- Framework-specific fixture functions are documented in test module docstrings explaining their role

<enforcement>
Claude Code MUST NOT skip or defer verification of test function naming conventions. All test functions in scope MUST be checked against these rules during code review and CI pipeline execution.
</enforcement>