# Enforce FastAPI Route Integration Testing with Response Model Validation: Path Parameter Patterns

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- FastAPI applications expose HTTP endpoints with typed response models using Pydantic BaseModel classes for validation and serialization
- Integration test fixtures demonstrate route definitions with explicit response_model parameters across multiple endpoint patterns including single objects, lists, and dictionaries
- Route handlers use dependency injection via Depends() for parameter resolution and authorization checks, requiring integration-level testing to verify the full request-response cycle
- Test fixtures include path parameter validation patterns (simple, prefixed, typed with :path) that must be verified at the integration layer to ensure routing correctness

## Problem Statement

FastAPI applications require integration-level verification of route definitions, response model contracts, and dependency injection behavior to ensure that API endpoints correctly validate inputs, serialize outputs, and enforce security constraints across the full HTTP request-response cycle, which cannot be adequately tested through unit tests alone.

## Decision

1. SHOULD: Path parameter patterns including type converters (:path, :int) SHOULD be validated through integration tests that exercise actual routing behavior

## Policy Block

- SHOULD Path parameter patterns including type converters (:path, :int) SHOULD be validated through integration tests that exercise actual routing behavior

## Rationale

- Evidence from FAST001.py and FAST003.py test fixtures shows systematic use of response_model parameters across multiple endpoint patterns, indicating a deliberate contract-first API design approach
- The presence of Depends() dependency injection patterns in FAST003.py demonstrates that route handlers rely on runtime resolution that cannot be verified without integration testing
- Path parameter validation patterns with type converters and complex routing rules require integration-level verification to catch routing misconfigurations that would only manifest at runtime
- Pydantic BaseModel classes serve dual purposes as both input validation and output serialization contracts, making integration testing essential for verifying end-to-end type safety

## Consequences

Positive:
- Integration tests provide runtime verification of FastAPI routing, dependency injection, and response serialization behavior that static analysis cannot detect
- Explicit response_model declarations create enforceable API contracts that prevent accidental exposure of internal data structures
- Pydantic validation at integration test level catches serialization errors and type mismatches before deployment
- Dependency injection testing verifies authorization and parameter resolution chains, improving security posture

Negative:
- Integration tests are slower to execute than unit tests, increasing CI/CD pipeline duration
- Test fixtures require maintenance when API contracts change, creating additional development overhead
- Complex dependency injection chains may require extensive test setup and mocking infrastructure
- Integration test failures can be harder to diagnose than unit test failures due to multiple interacting components

## Alternatives

- Rely solely on unit tests for route handlers with mocked dependencies (rejected)
  Rejected because: Unit tests cannot verify actual FastAPI routing behavior, path parameter parsing, or Pydantic serialization at runtime, leaving critical integration points untested
  When valid: Acceptable only for internal helper functions that do not directly handle HTTP requests
- Use OpenAPI schema validation without runtime integration tests (rejected)
  Rejected because: OpenAPI schemas validate contract definitions but do not verify actual runtime behavior, dependency injection, or error handling paths
  When valid: Useful as a complementary validation layer but insufficient as the sole testing strategy
- Implement contract testing with consumer-driven contracts (deferred)
  Rejected because: Contract testing provides valuable cross-service validation but requires additional tooling and coordination with API consumers
  When valid: Recommended for microservice architectures with multiple consumer teams requiring stable API contracts

## Risks

- Integration test suite becomes slow and brittle as API surface area grows, discouraging developers from running tests locally
  Mitigation: Implement test parallelization, use in-memory databases for test fixtures, and establish clear test categorization to enable selective test execution
  Owner: engineering team
- Complex dependency injection chains create test setup complexity that obscures actual test intent and increases maintenance burden
  Mitigation: Provide reusable test fixtures and factory functions for common dependency patterns, document dependency injection testing patterns in team guidelines
  Owner: engineering team
- Response model changes may break multiple integration tests simultaneously, creating large refactoring efforts during API evolution
  Mitigation: Use API versioning strategies, implement backward compatibility testing, and establish deprecation processes for breaking changes
  Owner: engineering team

## Implementation Notes

- Use FastAPI TestClient for integration tests to simulate HTTP requests without requiring a running server instance
- Organize integration tests by API resource or domain boundary rather than by technical layer to improve test maintainability
- Create reusable fixtures for common Pydantic models and dependency injection patterns to reduce test setup boilerplate
- Implement test data builders or factories for complex request/response models to make test intent clear and reduce coupling to model structure

## Continuation Context


Verify commands:
- grep -r "response_model=" --include="*.py" | grep -E "@app\.(get|post|put|delete|patch)" | wc -l
- grep -r "TestClient" --include="test_*.py" | wc -l
- grep -r "Depends(" --include="*.py" | grep -E "@app\.(get|post|put|delete|patch)" | wc -l

Accept when:
- All FastAPI route handlers declare explicit response_model parameters and have corresponding integration tests
- Integration test suite includes coverage for dependency injection chains and path parameter validation patterns
- Verification commands show consistent presence of response_model declarations, TestClient usage, and Depends() patterns across the codebase

## Enforcement

- Verified by: CI pipeline executes integration test suite on every pull request
- Verified by: Code review checklist includes verification of response_model declarations and corresponding integration tests
- Verified by: Static analysis tools detect FastAPI routes without explicit response_model parameters
- Violation handling: Pull requests with new FastAPI routes lacking response_model declarations are blocked from merge
- Violation handling: Missing integration tests for new endpoints trigger automated review comments requesting test coverage
- Violation handling: Quarterly architecture reviews audit API endpoints for compliance with integration testing standards
- Exception process: Exceptions for internal-only endpoints or health check routes may be granted through architecture review
- Exception process: Temporary waivers for prototype or experimental endpoints require documented technical debt tickets
- Exception process: All exceptions must be documented in ADR amendments with clear justification and expiration criteria