# Standardize Test Function Naming with Async Framework Prefixes: Test Functions Validating

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- Test fixtures for linter validation require consistent naming conventions to distinguish between async framework implementations (trio, anyio) and synchronous test patterns
- The codebase contains test files validating FastAPI parameter handling and async framework helper functions, where test function names encode both the framework context and the specific validation scenario
- Test functions follow a pattern of prefixing with 'test_' followed by framework identifiers (anyio, trio) or feature descriptors (ellipsis_query, ellipsis_header), establishing a discoverable naming taxonomy
- The pattern appears in linter test fixtures where multiple async frameworks (trio, anyio) and web frameworks (fastapi) require isolated test cases to validate framework-specific linting rules

## Problem Statement

Test functions validating async framework behavior and web framework parameter patterns lack a consistent naming convention that clearly identifies the framework under test, the validation scenario, and the async execution model, making it difficult to maintain framework-specific test isolation and discover relevant test cases during linter rule development.

## Decision

1. MUST: Test functions validating web framework parameter handling MUST include the parameter type or validation scenario in the function name using the pattern 'test_{feature}_{parameter_type}'

## Policy Block

- MUST Test functions validating web framework parameter handling MUST include the parameter type or validation scenario in the function name using the pattern 'test_{feature}_{parameter_type}'

In scope:
- Test fixtures in linter resource directories (e.g., resources/test/fixtures/)
- Test functions validating async framework behavior (trio, anyio)
- Test functions validating web framework parameter patterns (fastapi)
- Test files named after linter rule identifiers (ASYNC115.py, ASYNC116.py, FAST002_2.py)

Out of scope:
- Production application code
- Unit tests for non-linter components
- Integration tests that span multiple frameworks
- Test utilities and fixtures that are not framework-specific validation tests

## Rationale

- The evidence shows 3 test fixture files with consistent naming patterns: test functions prefixed with framework identifiers (test_anyio_async116_helpers, test_trio_async115_helpers) or feature descriptors (test_ellipsis_query, test_ellipsis_header), indicating an established convention for framework-specific test isolation
- Linter validation requires precise test case identification to ensure rules are correctly applied to specific framework patterns; the naming convention encodes both the framework context (anyio, trio, fastapi) and the validation scenario (async115_helpers, ellipsis_query) in a single discoverable identifier
- The pattern supports maintainability by making test intent explicit: 'test_anyio_async116_helpers' immediately identifies the framework (anyio), the linter rule (ASYNC116), and the test category (helpers), reducing cognitive load during rule development and debugging
- The 91.37% confidence across 3 files demonstrates consistent application of this naming pattern in the linter test fixture domain, suggesting it is an intentional architectural choice rather than coincidental naming

## Consequences

Positive:
- Test discovery and navigation becomes more efficient as developers can quickly identify framework-specific test cases by scanning function names
- Framework isolation is enforced at the naming level, reducing the risk of cross-framework test pollution or incorrect linter rule application
- New linter rules can follow the established naming pattern, ensuring consistency across the growing test fixture library
- Test execution frameworks can leverage naming patterns for selective test filtering (e.g., running only trio tests or only fastapi tests)

Negative:
- Function names become longer and more verbose, potentially reducing readability in test output and stack traces
- Refactoring framework names or validation scenarios requires coordinated updates across test function names, docstrings, and potentially test discovery logic
- The pattern creates tight coupling between test naming and framework identity, making it harder to write generic tests that validate behavior across multiple frameworks
- New contributors must learn the naming convention taxonomy before writing conformant test fixtures, increasing onboarding complexity

## Alternatives

- Use generic test function names (e.g., 'test_async_helpers') with framework selection via parameterization or fixtures (rejected)
  Rejected because: Parameterization would obscure framework context in test names and make it harder to identify which framework is being validated in test output; the evidence shows explicit framework naming is preferred for linter fixture clarity
  When valid: When writing integration tests that validate identical behavior across multiple frameworks and framework-specific isolation is not required
- Organize tests by framework in separate directories (e.g., tests/trio/, tests/anyio/) with generic function names within each directory (rejected)
  Rejected because: The evidence shows test files are organized by linter rule identifier (ASYNC115.py, ASYNC116.py) rather than by framework, indicating that rule-based organization takes precedence over framework-based directory structure
  When valid: When the primary organizational axis is framework rather than linter rule, such as in framework-specific test suites outside the linter domain
- Use test class hierarchies with framework-specific subclasses to encode framework context (rejected)
  Rejected because: The evidence shows function-based tests rather than class-based tests, and the naming pattern already provides sufficient framework identification without additional class hierarchy complexity
  When valid: When test fixtures require significant shared setup logic that benefits from inheritance, or when the test framework mandates class-based organization

## Risks

- Inconsistent application of the naming convention across new test fixtures could fragment the pattern and reduce discoverability
  Mitigation: Implement linter rules or pre-commit hooks that validate test function naming patterns in fixture directories; document the naming convention in contributor guidelines with examples from existing fixtures
  Owner: Linter development team
- Framework name changes or deprecations (e.g., if anyio is replaced) would require mass renaming of test functions, creating merge conflicts and breaking git history
  Mitigation: Maintain a test naming convention document that maps framework identifiers to canonical names; use automated refactoring tools for bulk renames; consider framework aliases in test discovery logic to support gradual migration
  Owner: Engineering team
- The pattern may not scale to complex multi-framework scenarios where a single test validates interactions between multiple frameworks
  Mitigation: Define a secondary naming pattern for multi-framework tests (e.g., 'test_{framework1}_{framework2}_{scenario}') or use descriptive scenario names that imply multi-framework context; document exceptions to the primary pattern
  Owner: Linter development team

## Implementation Notes

- When creating new linter test fixtures, identify the primary framework under test (trio, anyio, fastapi) and include it as the first descriptive token after 'test_' in the function name
- For async framework tests, ensure the function is declared with 'async def' to match the async execution model being validated; synchronous tests should use 'def' even when testing async-related linting rules
- Use snake_case tokens that describe the validation scenario (e.g., 'async115_helpers', 'ellipsis_query') after the framework identifier, prioritizing clarity over brevity
- When a test file validates multiple scenarios for a single linter rule, group related test functions together and ensure naming consistency across the group (e.g., all ellipsis-related tests use 'test_ellipsis_{type}' pattern)

## Continuation Context


Verify commands:
- grep -r 'def test_' crates/ruff_linter/resources/test/fixtures/ | grep -E '(trio|anyio|fastapi)' | wc -l
- find crates/ruff_linter/resources/test/fixtures/ -name '*.py' -exec grep -l 'async def test_' {} \;
- grep -r 'def test_' crates/ruff_linter/resources/test/fixtures/ | grep -v -E '(trio|anyio|fastapi|ellipsis|simple)' | head -20

Accept when:
- Test functions in linter fixture directories include framework identifiers (trio, anyio, fastapi) or descriptive scenario tokens (ellipsis, simple) in their names
- Async framework validation tests are declared with 'async def' and include the framework name in the function identifier
- Test function names follow snake_case convention with tokens ordered as 'test_{framework}_{scenario}' or 'test_{feature}_{parameter_type}'

## Enforcement

- Verified by: Code review of new test fixture pull requests
- Verified by: Automated linting rules that validate test function naming patterns in fixture directories
- Verified by: CI pipeline checks that scan for test functions missing framework identifiers in their names
- Violation handling: Pull requests with non-conformant test function names receive automated comments identifying the violation and suggesting corrected names
- Violation handling: Linter rule violations are reported as warnings during local development and as errors in CI
- Violation handling: Existing violations are tracked in a technical debt backlog for gradual remediation
- Exception process: Developers may request exceptions for test functions that validate cross-framework behavior or generic patterns by documenting the rationale in the test file docstring
- Exception process: Exceptions must be approved by the linter development team lead during code review
- Exception process: Approved exceptions are recorded in a test naming convention exceptions registry with justification and expiration criteria