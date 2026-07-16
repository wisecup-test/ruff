# Standardize Integration Testing Through External API Call Patterns: Integration Test Fixtures

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- Test fixtures across the codebase demonstrate integration testing patterns through direct invocation of external API methods including Variable.get(), app.get(), app.post(), requests.get(), and httpx operations
- The pattern appears in test fixtures for multiple frameworks including Airflow (AIR003 rules), FastAPI (FAST001, FAST002, FAST003 rules), and async HTTP clients (ASYNC210 rules)
- Integration test cases validate framework-specific behaviors such as Airflow variable retrieval, FastAPI route handlers with dependency injection, and HTTP client usage in async contexts
- Test resources are organized by framework and rule category, suggesting a linter or static analysis tool that validates framework-specific integration patterns

## Problem Statement

Integration tests must validate interactions with external dependencies and framework APIs, but without standardized patterns for invoking these boundaries, test coverage becomes inconsistent and framework-specific behaviors may not be properly validated across different testing contexts.

## Decision

1. MUST: Integration test fixtures MUST invoke external API boundaries directly using framework-native methods (e.g., Variable.get() for Airflow, app.get()/app.post() for FastAPI, requests.get()/httpx.post() for HTTP clients)

## Policy Block

- MUST Integration test fixtures MUST invoke external API boundaries directly using framework-native methods (e.g., Variable.get() for Airflow, app.get()/app.post() for FastAPI, requests.get()/httpx.post() for HTTP clients)

## Rationale

- Evidence shows 10 test fixture files with 90-93% significance scores consistently demonstrating direct external API invocation patterns across Airflow, FastAPI, and HTTP client frameworks
- The pattern supports static analysis and linter validation by providing concrete test cases that exercise framework-specific integration boundaries
- Organizing test fixtures by framework and rule identifier enables systematic validation of framework-specific behaviors and maintains clear traceability between tests and the rules they validate
- Direct API invocation in test fixtures provides realistic integration test scenarios that mirror production usage patterns while remaining suitable for automated validation

## Consequences

Positive:
- Consistent integration testing approach across multiple frameworks enables reusable validation patterns and tooling
- Clear organization by framework and rule identifier improves test discoverability and maintenance
- Direct API invocation patterns provide high-fidelity integration test coverage that closely mirrors production usage
- Framework-specific test fixtures enable targeted validation of dependency injection, async patterns, and external client interactions

Negative:
- Test fixtures become tightly coupled to specific framework APIs, requiring updates when framework APIs change
- Direct external API invocation in tests may introduce flakiness or require mocking strategies for deterministic execution
- Framework-specific organization creates duplication when similar integration patterns exist across multiple frameworks
- High significance scores (90-93%) across test fixtures may indicate over-reliance on integration tests rather than unit tests for validation

## Alternatives

- Use mock objects or test doubles instead of direct external API invocation (rejected)
  Rejected because: Mocking would reduce integration test fidelity and fail to validate actual framework behavior and API contracts
  When valid: When testing pure business logic in isolation or when external dependencies are unavailable
- Organize test fixtures by integration pattern type rather than framework (rejected)
  Rejected because: Framework-specific organization aligns with linter rule structure and enables targeted validation of framework-specific behaviors
  When valid: When testing cross-framework integration patterns or shared abstractions
- Generate test fixtures programmatically from API specifications (deferred)
  Rejected because: Current evidence shows manually authored fixtures; programmatic generation would require additional tooling investment
  When valid: When API specifications are available and test coverage needs to scale across many endpoints

## Risks

- Test fixtures may become outdated as framework APIs evolve, leading to false positives or negatives in validation
  Mitigation: Implement CI checks that validate test fixtures against current framework versions and update fixtures as part of dependency upgrade process
  Owner: engineering team
- Direct external API calls in test fixtures may introduce non-deterministic behavior or require network access
  Mitigation: Use test-specific configuration or environment variables to control external dependencies and ensure fixtures can run in isolated environments
  Owner: engineering team
- Framework-specific test organization may create maintenance burden as number of supported frameworks grows
  Mitigation: Establish shared test utilities and patterns that can be reused across framework-specific fixtures to reduce duplication
  Owner: engineering team

## Implementation Notes

- Place test fixtures in framework-specific directories following the pattern: resources/test/fixtures/{framework}/{rule_id}.py
- Include both positive test cases (valid API usage) and negative test cases (invalid usage) to validate detection capabilities
- For FastAPI tests, combine route handler definitions with dependency injection patterns (Depends, Security) to validate complete integration scenarios
- For async frameworks, ensure test fixtures properly distinguish between sync and async API invocation patterns using appropriate async/await syntax
- Document the specific framework version and API contracts that each test fixture validates to support future maintenance

## Continuation Context


Verify commands:
- find . -path '*/test/fixtures/*' -name '*.py' | xargs grep -l 'Variable\.get\|app\.get\|app\.post\|requests\.get\|httpx\.'
- grep -r 'testing\.integration=' crates/*/resources/test/fixtures/ | wc -l
- find crates/*/resources/test/fixtures -type d -mindepth 1 -maxdepth 1 | grep -E '(airflow|fastapi|flake8)'

Accept when:
- Test fixture files contain direct invocations of framework-specific external APIs (Variable.get, app.get, requests.get, etc.)
- Test fixtures are organized in framework-specific directories with rule identifiers in filenames
- Integration test patterns are detected with significance scores above 90% across at least 10 fixture files

## Enforcement

- Verified by: Automated pattern detection pipeline scanning test fixture files for integration testing signatures
- Verified by: CI validation ensuring test fixtures follow framework-specific organization structure
- Verified by: Code review verification that new test fixtures include appropriate external API invocations
- Violation handling: Pattern detection pipeline flags test fixtures with significance scores below 90% for review
- Violation handling: CI fails if test fixtures are not organized in framework-specific directories
- Violation handling: Pull requests adding test fixtures without external API invocations require justification
- Exception process: Unit tests that intentionally avoid external API calls are exempt and should be placed outside the fixtures/integration directory structure
- Exception process: Test fixtures for new frameworks not yet in the detection pipeline require manual review and approval
- Exception process: Temporary test fixtures for experimental features may bypass organization requirements with documented technical debt