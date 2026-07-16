# Standardize FastAPI Route Definition Pattern for Internal API Boundaries: Authentication Authorization Dependencies

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase uses FastAPI framework decorators (@app.get, @app.post, router) to define HTTP endpoint boundaries across multiple test fixture files
- Service definitions consistently employ FastAPI's dependency injection system (Depends, Security) for cross-cutting concerns like authentication and authorization
- Pydantic BaseModel classes (Item) are used for request/response validation and type safety at API boundaries
- Route handlers demonstrate a pattern of mixing query parameters (Query), path parameters, and dependency-injected parameters in function signatures
- The pattern appears in test fixtures for a linter tool (ruff_linter), suggesting these conventions are being enforced or validated as part of code quality checks

## Problem Statement

Internal API boundaries need consistent definition patterns to ensure predictable service contracts, proper separation of concerns, and maintainable integration points. Without standardized route definition conventions, teams may implement incompatible patterns for parameter handling, dependency injection ordering, and response modeling, leading to inconsistent API behavior and increased integration complexity.

## Decision

1. MUST: Authentication and authorization dependencies MUST use FastAPI's Depends() or Security() mechanisms rather than manual parameter extraction

## Policy Block

- MUST Authentication and authorization dependencies MUST use FastAPI's Depends() or Security() mechanisms rather than manual parameter extraction

In scope:
- All FastAPI application instances and APIRouter instances
- HTTP route handler functions decorated with @app.get, @app.post, @router.get, @router.post, etc.
- Pydantic models used for request/response serialization
- Dependency injection functions used with Depends() and Security()
- Query, Path, Body, and other FastAPI parameter declaration utilities

Out of scope:
- External API clients or third-party integrations
- Non-FastAPI web frameworks or HTTP servers
- Internal service-to-service communication using non-HTTP protocols
- Background task definitions not exposed as HTTP endpoints
- Static file serving or template rendering endpoints

## Rationale

- The evidence shows consistent use of FastAPI decorators and Pydantic models across 3 test fixture files with 91.70% confidence, indicating an established pattern
- FastAPI's dependency injection system (Depends, Security) provides declarative separation of cross-cutting concerns from business logic, as evidenced by authentication parameter handling
- Explicit response_model declarations enable automatic OpenAPI schema generation and runtime validation, supporting API contract enforcement
- The pattern's presence in linter test fixtures suggests organizational intent to enforce these conventions through automated tooling

## Consequences

Positive:
- Consistent API boundary definitions improve developer onboarding and reduce cognitive load when working across services
- Automatic request/response validation through Pydantic reduces runtime errors and improves API reliability
- Dependency injection pattern enables testability by allowing mock injection for authentication and other cross-cutting concerns
- OpenAPI schema generation from decorators and response models provides automatic API documentation

Negative:
- Teams must learn FastAPI-specific conventions and decorators, increasing framework coupling
- Complex parameter ordering rules (dependencies after explicit parameters) may cause confusion and require linter enforcement
- Pydantic model definitions add boilerplate for simple endpoints that could use primitive types
- Migration from other frameworks requires rewriting route definitions to match FastAPI patterns

## Alternatives

- Use plain Flask or Django route definitions without dependency injection framework (rejected)
  Rejected because: Lacks built-in dependency injection and automatic validation, requiring manual implementation of cross-cutting concerns and increasing boilerplate
  When valid: For simple services with minimal cross-cutting concerns or when team expertise is strongly centered on Flask/Django
- Adopt GraphQL with schema-first approach instead of REST endpoints (rejected)
  Rejected because: Evidence shows established REST/HTTP patterns with FastAPI; GraphQL would require complete rewrite and different tooling ecosystem
  When valid: For new services with complex data fetching requirements and flexible client needs
- Use dataclasses with manual validation instead of Pydantic models (rejected)
  Rejected because: Loses automatic validation, serialization, and OpenAPI schema generation that FastAPI provides through Pydantic integration
  When valid: For internal-only services where API documentation and runtime validation are not critical

## Risks

- FastAPI framework lock-in makes future migration to alternative frameworks costly
  Mitigation: Isolate business logic from route handlers using service layer pattern; keep handlers thin with only routing concerns
  Owner: engineering team
- Inconsistent parameter ordering in existing code may violate SHOULD rules without automated enforcement
  Mitigation: Implement linter rules (as evidenced by ruff_linter fixtures) to detect and flag parameter ordering violations in CI
  Owner: platform team
- Complex Pydantic models may introduce performance overhead for high-throughput endpoints
  Mitigation: Profile critical paths and consider selective use of response_model_exclude_unset or response_model_by_alias for optimization
  Owner: engineering team

## Implementation Notes

- Use ruff_linter or similar tooling to enforce FAST001 and FAST002 rules for response_model declarations and Query parameter usage
- Establish a service layer pattern where route handlers delegate to service functions, keeping handlers focused on HTTP concerns
- Create shared Pydantic base models for common response patterns (pagination, error responses) to reduce duplication
- Document parameter ordering conventions (explicit params, then Query/Path params, then Depends params) in team style guide

## Continuation Context


Verify commands:
- grep -r '@app\.(get\|post\|put\|delete)' --include='*.py' | grep -v 'response_model' && echo 'Found routes without response_model' || echo 'OK'
- grep -r 'Query()' --include='*.py' | grep 'Query("")' && echo 'Found Query with empty string default' || echo 'OK'
- python -m pytest tests/ -k 'fastapi' -v

Accept when:
- All route handlers use FastAPI decorators with explicit path strings and response_model declarations for structured responses
- Pydantic BaseModel subclasses are used for all request/response data structures requiring validation
- Linter checks (FAST001, FAST002) pass without violations in CI pipeline

## Enforcement

- Verified by: Automated linter checks (ruff_linter with FAST001, FAST002 rules) in CI pipeline
- Verified by: Code review checklist verification for new route handler implementations
- Verified by: Static type checking with mypy to verify Pydantic model usage
- Violation handling: CI pipeline fails on linter violations, blocking merge until resolved
- Violation handling: Code review feedback requires revision before approval
- Violation handling: Existing violations logged as technical debt items for remediation
- Exception process: Document exception rationale in code comments with NOQA directive for linter
- Exception process: Obtain approval from tech lead or architect for pattern deviations
- Exception process: Record exception in ADR updates or supplementary decision log