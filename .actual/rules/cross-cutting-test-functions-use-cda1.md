# Standardize Test Framework Function Naming with test_ Prefix: Test Functions Use

These rules are ALWAYS ACTIVE for all test functions in dedicated test directories and test fixture files intended for automated test discovery and execution.

### Rules

- **R-TEST-001** MUST: All test functions intended for automated discovery use the `test_` prefix in their function name (e.g., `def test_*` or `async def test_*`).
- **R-TEST-002** MAY: Test functions MAY use framework-specific decorators (@task, @pytest.fixture, @app.get) in addition to the test_ naming convention.
- **R-TEST-003** MUST: Helper functions within test modules use non-test naming patterns (underscore prefix `_helper_function` or clear helper names) to avoid accidental discovery.
- **R-TEST-004** MUST: Fixture functions decorated with @pytest.fixture or similar framework-specific decorators that provide test dependencies rather than execute tests are exempt from the test_ prefix requirement and MUST be documented in test module docstrings.
- **R-TEST-005** SHOULD: Test files be located in dedicated test directories (resources/test/fixtures/, tests/) to separate test code from application code.
- **R-TEST-006** SHOULD: Framework-specific decorators and their relationship to test execution be documented in test module docstrings.

### Verify

```bash
# Count test functions with test_ prefix
grep -r 'def test_' tests/ resources/test/fixtures/ | wc -l

# Count async test functions with test_ prefix
grep -r 'async def test_' tests/ resources/test/fixtures/ | wc -l

# Find test files without any test_ functions (excluding __init__.py)
find tests/ resources/test/fixtures/ -name '*.py' -exec grep -L 'def test_\|async def test_' {} \; | grep -v __init__.py
```

**Accept when:**
- All test functions intended for automated discovery use the `test_` prefix in their function name
- Test discovery tools successfully identify and execute all test cases without manual configuration
- Helper functions within test modules use non-test naming patterns (underscore prefix or clear helper names) to avoid accidental discovery
- Framework-specific fixture functions are documented as exceptions in test module docstrings
- No test functions are silently skipped due to missing `test_` prefix

<enforcement>
Claude Code MUST NOT skip or defer verification of test function naming conventions. All test functions in scope MUST be verified to comply with the `test_` prefix requirement or be explicitly documented as exceptions.
</enforcement>