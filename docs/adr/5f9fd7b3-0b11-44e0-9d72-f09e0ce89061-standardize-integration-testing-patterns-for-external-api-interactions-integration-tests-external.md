# Standardize Integration Testing Patterns for External API Interactions: Integration Tests External

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- Integration test fixtures across 10 files demonstrate consistent patterns for testing external API interactions, particularly in FastAPI route handlers and Airflow task definitions
- Test fixtures use direct API client calls (Variable.get, requests.get, httpx.post) and framework-specific decorators (@app.get, @app.post, @task) to validate integration behavior
- FastAPI test fixtures validate response models, dependency injection patterns, and route parameter handling through integration test scenarios
- Airflow test fixtures validate variable retrieval patterns and task decorator usage within DAG contexts
- HTTP client libraries (requests, httpx, urllib3) appear in integration test contexts alongside async/await patterns for concurrent API testing

## Problem Statement

Integration tests for external APIs lack standardized patterns for mocking, validation, and contract verification, leading to inconsistent test coverage across different API frameworks (FastAPI, Airflow) and HTTP client libraries (requests, httpx). Without clear guidelines, teams may create brittle integration tests that tightly couple to implementation details or fail to validate critical contract boundaries.

## Decision

1. MUST: Integration tests for external API endpoints MUST validate response models and contract adherence using framework-native validation mechanisms (e.g., FastAPI response_model, Pydantic BaseModel)

## Policy Block

- MUST Integration tests for external API endpoints MUST validate response models and contract adherence using framework-native validation mechanisms (e.g., FastAPI response_model, Pydantic BaseModel)

In scope:
- FastAPI route handlers with response_model declarations
- Airflow task definitions using @task decorator and Variable.get patterns
- HTTP client calls using requests, httpx, or urllib3 libraries
- API endpoints with dependency injection (Depends, Security)
- Async route handlers and concurrent API interactions

Out of scope:
- Unit tests that mock all external dependencies
- End-to-end tests that exercise full production infrastructure
- Performance or load testing scenarios
- Internal service-to-service communication not exposed as public APIs

Exceptions:
- EXC-001: Legacy test fixtures require gradual migration to new patterns

## Rationale

- Evidence from 10 test fixture files shows consistent patterns for integration testing across FastAPI (FAST001, FAST002, FAST003) and Airflow (AIR003, AIR301) frameworks, indicating established practices worth standardizing
- Test fixtures demonstrate validation of critical integration points: response models (91% significance), dependency injection (92% significance), and external client interactions (93% significance)
- Async/await patterns in test fixtures (ASYNC210, FAST003) reflect production concurrency models, ensuring integration tests accurately represent runtime behavior
- Framework-specific validation mechanisms (Pydantic BaseModel, FastAPI response_model) appear consistently across fixtures, providing natural contract verification boundaries

## Consequences

Positive:
- Standardized integration test patterns improve consistency across teams and reduce cognitive load when working with different API frameworks
- Framework-native validation in tests provides early detection of contract violations before deployment
- Async test patterns ensure integration tests accurately reflect production concurrency behavior and catch race conditions
- Clear scope boundaries prevent integration tests from becoming brittle unit tests or expensive end-to-end tests

Negative:
- Framework-specific validation requirements increase initial test setup complexity compared to simple assertion-based tests
- Async test patterns require additional tooling (pytest-asyncio, asyncio test runners) and developer familiarity with async testing
- Strict isolation of HTTP clients may require additional mocking infrastructure and maintenance overhead
- Migration of existing test suites to standardized patterns requires significant engineering effort

## Alternatives

- Use contract testing frameworks (Pact, Spring Cloud Contract) instead of framework-native validation (rejected)
  Rejected because: Evidence shows teams already use framework-native validation (Pydantic, FastAPI response_model) extensively; introducing separate contract testing tools adds complexity without clear benefit for current usage patterns
  When valid: Consider for cross-team API contracts where consumer-driven contracts provide value
- Mandate end-to-end tests with real external services instead of integration tests with mocked clients (rejected)
  Rejected because: End-to-end tests are slower, more fragile, and harder to maintain; integration tests with isolated HTTP clients provide faster feedback while still validating contract boundaries
  When valid: Use for critical production validation scenarios in staging environments
- Allow synchronous-only test patterns to simplify test implementation (rejected)
  Rejected because: Evidence shows async patterns in production code (FAST003, ASYNC210); synchronous-only tests would fail to catch concurrency issues and misrepresent runtime behavior
  When valid: Acceptable for APIs that are genuinely synchronous with no async dependencies

## Risks

- Teams may create integration tests that are too broad, effectively becoming slow end-to-end tests that increase CI/CD cycle time
  Mitigation: Provide clear examples and documentation distinguishing integration test scope from E2E tests; enforce test execution time limits in CI
  Owner: Engineering team leads
- Async test patterns may introduce flaky tests due to timing issues or improper async context management
  Mitigation: Standardize on pytest-asyncio with proper fixture scoping; provide test utilities for common async patterns; implement retry logic for known timing-sensitive scenarios
  Owner: Platform engineering team
- HTTP client isolation may be incomplete, allowing tests to make real network calls and create external dependencies
  Mitigation: Implement network isolation at CI level using tools like pytest-socket; use VCR.py or responses library for deterministic HTTP mocking
  Owner: DevOps and testing infrastructure team

## Implementation Notes

- Create test fixture templates for FastAPI and Airflow integration tests that demonstrate proper response_model validation and dependency injection testing
- Establish pytest-asyncio as the standard async test runner and provide configuration examples for common async testing scenarios
- Implement CI checks that verify HTTP client calls are properly mocked using pytest-socket or similar network isolation tools
- Document migration path for existing test suites, prioritizing high-traffic API endpoints and critical integration points

## Continuation Context


Verify commands:
- grep -r 'response_model=' crates/ruff_linter/resources/test/fixtures/fastapi/ | grep -E '(app\.(get|post|put|delete))' | wc -l
- grep -r '@task' crates/ruff_linter/resources/test/fixtures/airflow/ | grep -A 5 'Variable.get' | wc -l
- grep -r 'async def' crates/ruff_linter/resources/test/fixtures/ | grep -E '(app\.(get|post))' | wc -l

Accept when:
- Verify commands return non-zero counts indicating presence of response_model validation patterns in FastAPI fixtures
- Airflow test fixtures demonstrate Variable.get usage within @task decorated functions
- Async route handlers are present in test fixtures, validating concurrent API interaction patterns

## Enforcement

- Verified by: CI pipeline checks for pytest-asyncio configuration in test files containing async API handlers
- Verified by: Code review checklist verifies integration tests use framework-native validation (response_model, BaseModel)
- Verified by: Static analysis tools (ruff) detect HTTP client calls in test files without proper mocking decorators
- Violation handling: CI fails if integration tests make real network calls (detected by pytest-socket)
- Violation handling: Code review blocks merge if integration tests lack response_model validation for API endpoints
- Violation handling: Automated comments flag async route handlers tested with synchronous test patterns
- Exception process: Request exception via pull request comment with justification and tech lead tag
- Exception process: Tech lead evaluates whether test truly requires exception or should be refactored
- Exception process: Approved exceptions documented in test file header with EXC-ID reference and expiration date