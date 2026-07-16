# Standardize Test Framework Function Naming with test_ Prefix: Test Fixture Files

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- Test functions across multiple test fixture files consistently use the test_ prefix naming convention, indicating an established pattern for test discovery and execution
- The codebase includes test fixtures for multiple frameworks including pytest, fastapi, airflow, trio, and anyio, demonstrating cross-framework test organization
- Test functions are decorated with framework-specific decorators (@task, @pytest.fixture, @app.get) while maintaining the test_ naming pattern for discoverability
- Test files are located in dedicated test fixture directories (resources/test/fixtures/) suggesting a structured test organization approach
- The pattern appears in both synchronous and asynchronous test functions, indicating consistent naming regardless of execution model

## Problem Statement

Without a consistent test function naming convention, test discovery tools cannot reliably identify and execute test cases, leading to incomplete test coverage reporting and potential gaps in automated testing. The codebase requires a standardized approach to naming test functions that works across multiple testing frameworks and execution models.

## Decision

1. MUST: Test fixture files containing test functions MUST be placed in designated test directories (e.g., resources/test/fixtures/, tests/)

## Policy Block

- MUST Test fixture files containing test functions MUST be placed in designated test directories (e.g., resources/test/fixtures/, tests/)

In scope:
- All test functions intended for automated test discovery
- Test fixtures for pytest, fastapi, airflow, trio, anyio, and similar frameworks
- Both synchronous (def test_*) and asynchronous (async def test_*) test functions
- Integration tests, unit tests, and fixture-based tests

Out of scope:
- Helper functions within test files that are not themselves test cases
- Test utility functions that support test execution but are not test cases
- Fixture functions decorated with @pytest.fixture that provide test dependencies
- Application code functions that happen to be tested

Exceptions:
- EX-001: Framework-specific fixture functions decorated with @pytest.fixture or similar decorators that provide test dependencies rather than execute tests
- EX-002: Helper functions within test modules that are called by test functions but do not themselves constitute independent test cases

## Rationale

- The pattern is observed across 6 files with 91.67% confidence, indicating strong consistency in test function naming conventions
- Test discovery tools in pytest and similar frameworks rely on the test_ prefix to automatically identify and collect test cases for execution
- Consistent naming enables developers to quickly identify test functions when navigating codebases and reviewing test coverage
- The pattern works uniformly across multiple testing frameworks (pytest, fastapi, airflow, trio, anyio) demonstrating framework-agnostic applicability

## Consequences

Positive:
- Automated test discovery tools can reliably identify and execute all test cases without manual configuration
- Developers can quickly identify test functions through consistent naming patterns when reading code
- Test coverage tools can accurately report on test execution and coverage metrics
- The pattern works consistently across multiple testing frameworks reducing cognitive load when switching contexts

Negative:
- Test function names may become verbose when following both the test_ prefix and descriptive naming requirements
- Developers must remember to use the test_ prefix for all test functions or risk tests being silently skipped
- Helper functions within test files require careful naming to avoid accidental test discovery
- Refactoring function names requires updating the test_ prefix which may impact test discovery configuration

## Alternatives

- Use class-based test organization with Test prefix on class names instead of function-level test_ prefix (rejected)
  Rejected because: The evidence shows function-based tests are the dominant pattern across the codebase, and class-based organization would require significant refactoring
  When valid: When organizing complex test suites with shared setup/teardown logic that benefits from class inheritance
- Rely on explicit test registration through decorators only without naming convention requirements (rejected)
  Rejected because: Decorator-only approaches are framework-specific and would not provide the cross-framework consistency observed in the evidence
  When valid: When working within a single testing framework with strong decorator-based test discovery
- Use configuration files to explicitly list test functions without relying on naming conventions (rejected)
  Rejected because: Explicit configuration creates maintenance overhead and risks becoming out of sync with actual test code
  When valid: When test discovery must be tightly controlled or when tests are dynamically generated

## Risks

- Test functions without the test_ prefix may be silently skipped during test execution, leading to false confidence in test coverage
  Mitigation: Implement pre-commit hooks and CI checks that verify all functions in test files follow naming conventions or are explicitly marked as helpers
  Owner: Engineering team
- Overly verbose test function names may reduce code readability when combining test_ prefix with descriptive scenario names
  Mitigation: Establish team guidelines for balancing descriptiveness with brevity, and use docstrings for detailed test descriptions
  Owner: Test lead
- Helper functions may be accidentally discovered as tests if naming conventions are not carefully followed
  Mitigation: Prefix helper functions with underscore or use clear non-test naming patterns, and document exceptions in test module docstrings
  Owner: Engineering team

## Implementation Notes

- Use pytest or similar test discovery tools configured to collect functions matching the test_* pattern
- Place test files in dedicated test directories (resources/test/fixtures/, tests/) to separate test code from application code
- For helper functions within test modules, use underscore prefix (_helper_function) or clear non-test naming to prevent accidental discovery
- Document framework-specific decorators (@pytest.fixture, @task, @app.get) in test module docstrings to clarify their relationship to test execution
- When writing async tests, use 'async def test_*' to maintain naming consistency while supporting asynchronous execution models

## Continuation Context


Verify commands:
- grep -r 'def test_' tests/ resources/test/fixtures/ | wc -l
- grep -r 'async def test_' tests/ resources/test/fixtures/ | wc -l
- find tests/ resources/test/fixtures/ -name '*.py' -exec grep -L 'def test_\|async def test_' {} \; | grep -v __init__.py

Accept when:
- All test functions intended for automated discovery use the test_ prefix in their function name
- Test discovery tools successfully identify and execute all test cases without manual configuration
- Helper functions within test modules use non-test naming patterns (underscore prefix or clear helper names) to avoid accidental discovery

## Enforcement

- Verified by: Automated CI pipeline checks that verify test function naming conventions
- Verified by: Code review process that validates test function names follow the test_ prefix pattern
- Verified by: Pre-commit hooks that scan for test functions without proper naming
- Violation handling: CI pipeline fails if test functions are found without the test_ prefix in test directories
- Violation handling: Code review feedback requests renaming of non-compliant test functions
- Violation handling: Test coverage reports flag potential missing tests based on function naming patterns
- Exception process: Document exception rationale in test module docstring explaining why a function does not follow the test_ naming convention
- Exception process: Obtain test lead approval for fixture functions or helper functions that require exception from naming convention
- Exception process: Add explicit markers or comments to indicate non-test functions within test files