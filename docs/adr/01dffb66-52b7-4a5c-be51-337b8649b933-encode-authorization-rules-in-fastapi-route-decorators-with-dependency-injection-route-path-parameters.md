# Encode Authorization Rules in FastAPI Route Decorators with Dependency Injection: Route Path Parameters

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is always active for all FastAPI route handlers that require authorization or business rule enforcement.

## Context

- FastAPI route handlers require authorization and business rule validation before executing endpoint logic
- Path parameters extracted from route decorators (e.g., thing_id, isbn, author/title) need validation and authorization checks
- Dependency injection via Depends() provides a declarative mechanism to inject authorization logic into route handlers
- Pydantic models (BaseModel) are used for request validation, establishing a pattern of declarative validation
- Async route handlers require non-blocking authorization checks to maintain concurrency performance

## Problem Statement

FastAPI applications need a consistent, maintainable approach to encode authorization rules and business logic validation for route handlers that extract path parameters, while maintaining async performance characteristics and avoiding scattered imperative checks throughout endpoint implementations.

## Decision

1. MUST: Route path parameters declared in @app.get() decorators MUST be validated by corresponding dependency functions when authorization depends on those parameters

## Policy Block

- MUST Route path parameters declared in @app.get() decorators MUST be validated by corresponding dependency functions when authorization depends on those parameters

In scope:
- All FastAPI route handlers decorated with @app.get(), @app.post(), @app.put(), @app.delete(), @app.patch()
- Authorization functions used with Depends() that validate path parameters
- Pydantic models used for request body validation
- Async route handlers that require authorization checks

Out of scope:
- Middleware-level authentication (handled separately from route-specific authorization)
- Static file serving routes without business logic
- Health check and monitoring endpoints without authorization requirements
- WebSocket endpoints (different authorization pattern)

Exceptions:
- EXC-001: Public endpoints with no authorization requirements
- EXC-002: Legacy endpoints undergoing migration to dependency injection pattern

## Rationale

- The evidence shows consistent use of @app.get() decorators with path parameters (thing_id, isbn, author/title) combined with Depends() for dependency injection, establishing a declarative authorization pattern
- Pydantic BaseModel usage for validation (PydanticParams) demonstrates a preference for type-safe, declarative validation over imperative checks
- Async function definitions (async def) across route handlers indicate performance requirements that necessitate non-blocking authorization checks
- Multiple dependency functions (takes_thing_id, something_else) show reusable authorization logic separated from endpoint implementations

## Consequences

Positive:
- Authorization logic becomes reusable across multiple route handlers through dependency injection
- Type safety and automatic validation provided by Pydantic models reduce runtime errors
- Declarative authorization rules are easier to audit and test in isolation from endpoint logic
- Async dependencies maintain non-blocking performance characteristics for I/O-bound authorization checks

Negative:
- Dependency injection adds indirection that may obscure authorization flow for developers unfamiliar with FastAPI patterns
- Complex authorization rules may require multiple nested dependencies, increasing cognitive load
- Debugging authorization failures requires understanding FastAPI's dependency resolution order
- Unresolved or unknown dependencies (as seen in unknown_unresolved, unknown_not_function) can fail silently or at runtime rather than at definition time

## Alternatives

- Implement authorization checks directly in route handler bodies using imperative if/else logic (rejected)
  Rejected because: Leads to code duplication, makes authorization logic harder to test in isolation, and violates separation of concerns
  When valid: Only for one-off endpoints with unique authorization requirements that will never be reused
- Use FastAPI middleware for all authorization checks at the application level (rejected)
  Rejected because: Middleware cannot access route-specific path parameters for fine-grained authorization decisions; suitable only for authentication, not authorization
  When valid: For global authentication requirements that apply uniformly across all routes
- Implement custom decorator pattern wrapping route handlers with authorization logic (rejected)
  Rejected because: Duplicates FastAPI's existing dependency injection mechanism, adds framework-specific complexity, and reduces interoperability with FastAPI ecosystem tools
  When valid: When migrating from non-FastAPI frameworks and gradual adoption is required

## Risks

- Unresolved or incorrectly typed dependencies may fail at runtime rather than at application startup, causing production authorization bypasses
  Mitigation: Implement startup tests that exercise all route handlers with dependencies; use static type checking with mypy; add integration tests for authorization paths
  Owner: Engineering team
- Complex dependency chains may create performance bottlenecks if dependencies are not properly cached or if they perform redundant database queries
  Mitigation: Use FastAPI's dependency caching for expensive operations; monitor dependency execution time; implement request-scoped caching for authorization data
  Owner: Engineering team
- Inconsistent naming between path parameters and dependency function parameters may cause FastAPI to fail parameter injection silently
  Mitigation: Enforce naming conventions through linting rules; document parameter naming requirements; add tests verifying parameter injection
  Owner: Engineering team

## Implementation Notes

- Define authorization dependency functions in a dedicated module (e.g., dependencies.py or auth.py) to centralize business rules
- Use FastAPI's dependency_overrides feature in tests to mock authorization dependencies without modifying route handlers
- Document the authorization requirements for each route handler in docstrings, referencing the dependency functions used
- Consider using FastAPI's Security dependencies (OAuth2, APIKeyHeader) for standardized authentication patterns before custom authorization dependencies
- Use Pydantic's Field validators for complex path parameter validation rules that go beyond type checking

## Continuation Context


Verify commands:
- grep -r "@app\.(get|post|put|delete|patch)" --include="*.py" | grep -v "Depends(" | grep "{.*}" || echo "All routes with path params use Depends"
- grep -r "def.*Depends(" --include="*.py" | grep -v "async def" | wc -l
- python -m pytest tests/test_authorization.py -v --cov=app.dependencies

Accept when:
- All FastAPI route handlers with path parameters that require authorization use Depends() to inject authorization logic
- Authorization dependency functions are defined separately from route handler implementations and are reusable
- Integration tests verify that authorization dependencies correctly validate path parameters and reject unauthorized requests

## Enforcement

- Verified by: Automated linting with custom rules detecting route handlers with path parameters missing Depends()
- Verified by: Code review checklist requiring authorization dependency verification for new routes
- Verified by: Integration test suite with minimum coverage requirements for authorization paths
- Verified by: Static analysis with mypy to verify dependency function signatures match path parameters
- Violation handling: CI pipeline fails if linting rules detect routes with path parameters missing authorization dependencies
- Violation handling: Pull requests blocked until code review confirms authorization dependencies are properly implemented
- Violation handling: Security review triggered for any routes that bypass standard authorization patterns
- Violation handling: Post-deployment monitoring alerts on authorization failures to detect runtime dependency resolution issues
- Exception process: Document exception rationale in route handler docstring with reference to approved exception ID
- Exception process: Obtain tech lead approval for public endpoints without authorization requirements
- Exception process: Create tracking ticket for legacy endpoints with migration timeline to standard pattern
- Exception process: Security team review required for any custom authorization implementations outside Depends() pattern