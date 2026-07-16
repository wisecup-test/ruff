# Standardize FastAPI Route Decorator Pattern for Service Endpoint Definitions: Query Parameters Headers

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- FastAPI route decorators (@app.get, @app.post) are consistently used across 5 files to define HTTP service endpoints with explicit path patterns and HTTP methods
- The codebase demonstrates integration with Pydantic for request/response validation (BaseModel, Item) and FastAPI dependency injection (Depends, Query, Header, Security) for parameter handling
- Service definitions include path parameters with type hints ({thing_id}, {isbn}, {author}/{title}), query parameters with validation constraints, and response_model specifications
- The pattern coordinates API contract definitions, input validation, and dependency injection within a single decorator-based interface
- Test fixtures demonstrate linting rules (FAST001, FAST002, FAST003) enforcing specific FastAPI usage patterns, indicating organizational standards for service boundary definitions

## Problem Statement

Service endpoint definitions require a consistent approach to declaring HTTP routes, request/response contracts, parameter validation, and dependency injection. Without standardization, teams may define endpoints inconsistently, leading to fragmented API contracts, inconsistent validation patterns, and difficulty enforcing organizational linting rules across service boundaries.

## Decision

1. MUST: Query parameters, headers, and request bodies MUST use FastAPI parameter functions (Query, Header, Body, Cookie) with explicit defaults or ellipsis (...) for required parameters

## Policy Block

- MUST Query parameters, headers, and request bodies MUST use FastAPI parameter functions (Query, Header, Body, Cookie) with explicit defaults or ellipsis (...) for required parameters

In scope:
- FastAPI application route definitions using @app.get, @app.post, @app.put, @app.delete, @app.patch decorators
- APIRouter route definitions using @router.get, @router.post, etc.
- Endpoint handler functions that process HTTP requests and return responses
- Pydantic models used for request validation and response serialization
- FastAPI dependency injection using Depends, Security, Query, Header, Body, Cookie, Path

Out of scope:
- Internal service logic not directly exposed as HTTP endpoints
- Database models or ORM entities (unless also used as Pydantic response models)
- Background tasks or scheduled jobs not triggered by HTTP requests
- WebSocket endpoints (covered by separate patterns)
- Static file serving or template rendering

Exceptions:
- EXC-001: Legacy endpoints being migrated from another framework may temporarily use alternative patterns
- EXC-002: Performance-critical endpoints may bypass Pydantic validation for specific fields

## Rationale

- The evidence shows consistent use of FastAPI decorators across 5 test fixture files with 91.66% confidence, indicating an established organizational pattern for service boundary definitions
- FastAPI's decorator-based approach integrates route definition, parameter validation, dependency injection, and response serialization in a single cohesive interface, reducing boilerplate and improving maintainability
- The presence of linting rules (FAST001, FAST002, FAST003) in test fixtures demonstrates active enforcement of FastAPI usage patterns, validating the need for standardization
- Pydantic integration provides automatic request/response validation with type safety, reducing runtime errors and improving API contract clarity

## Consequences

Positive:
- Consistent API endpoint definitions across services improve code readability and reduce onboarding time for new developers
- Automatic request/response validation through Pydantic reduces manual validation code and catches type errors at the framework level
- Dependency injection pattern enables clean separation of cross-cutting concerns (auth, logging, database connections) from business logic
- Declarative route definitions with type hints enable automatic OpenAPI/Swagger documentation generation

Negative:
- Framework coupling to FastAPI makes migration to alternative frameworks more costly
- Decorator-based route definitions can become complex when handling multiple parameter sources (path, query, header, body)
- Pydantic validation overhead may impact performance for high-throughput endpoints processing large payloads
- Learning curve for developers unfamiliar with FastAPI's dependency injection and parameter declaration patterns

## Alternatives

- Use Flask with manual request parsing and validation (rejected)
  Rejected because: Requires significant boilerplate for request validation, lacks automatic OpenAPI generation, and does not provide built-in dependency injection
  When valid: Valid for simple services with minimal validation requirements or when Flask ecosystem integration is critical
- Use Django REST Framework with class-based views and serializers (rejected)
  Rejected because: Heavier framework with ORM coupling, more verbose serializer definitions, and less suitable for microservices architecture
  When valid: Valid for monolithic applications requiring Django ORM integration and admin interface
- Use raw ASGI with manual routing and validation (rejected)
  Rejected because: Requires implementing routing, validation, and dependency injection from scratch, significantly increasing development and maintenance costs
  When valid: Valid for performance-critical services where framework overhead is unacceptable and custom routing logic is required

## Risks

- FastAPI version upgrades may introduce breaking changes to decorator syntax or dependency injection behavior
  Mitigation: Pin FastAPI version in dependency management, establish upgrade testing protocol, monitor FastAPI changelog for breaking changes
  Owner: Platform Engineering Team
- Complex dependency injection chains may create implicit coupling and make testing difficult
  Mitigation: Limit dependency nesting depth, provide dependency override mechanisms for testing, document dependency graphs
  Owner: Engineering Team
- Pydantic validation errors may expose internal model structure in error responses
  Mitigation: Implement custom exception handlers to sanitize validation error responses, avoid exposing internal field names in public APIs
  Owner: Security Team

## Implementation Notes

- Define route handlers in dedicated router modules organized by domain or resource type (e.g., items_router.py, users_router.py)
- Use Annotated type hints with FastAPI parameter functions for cleaner syntax: Annotated[str, Query(description='...')] instead of parameter defaults
- Implement custom dependency functions for common patterns (authentication, pagination, database sessions) and reuse via Depends()
- Configure FastAPI application with custom exception handlers to standardize error response formats across all endpoints
- Use response_model_exclude_unset=True to omit null fields from responses when appropriate
- Leverage FastAPI's automatic OpenAPI generation by providing descriptions in route decorators and Pydantic model field definitions

## Continuation Context


Verify commands:
- grep -r '@app\.(get\|post\|put\|delete\|patch)' --include='*.py' | wc -l
- grep -r 'from fastapi import' --include='*.py' | grep -E '(Query|Header|Depends|Body)' | wc -l
- grep -r 'class.*BaseModel' --include='*.py' | wc -l
- python -m pytest tests/ -k 'FAST00' -v

Accept when:
- All HTTP endpoint definitions use FastAPI route decorators with explicit path patterns
- Query parameters, headers, and request bodies use FastAPI parameter functions (Query, Header, Body) rather than plain function parameters
- Request/response models inherit from Pydantic BaseModel with typed fields
- Linting rules FAST001, FAST002, FAST003 pass without violations in CI pipeline

## Enforcement

- Verified by: Ruff linter with custom FastAPI rules (FAST001, FAST002, FAST003) in CI pipeline
- Verified by: Code review checklist verifying route decorator usage and Pydantic model definitions
- Verified by: Automated tests validating endpoint response schemas match declared response_model
- Violation handling: CI pipeline fails on linting violations, blocking merge
- Violation handling: Code review requires explanation and remediation plan for non-compliant endpoints
- Violation handling: Quarterly architecture review identifies and prioritizes remediation of legacy endpoints
- Exception process: Submit exception request to architecture review board with performance benchmarks or migration plan
- Exception process: Document approved exceptions in endpoint docstrings with expiration date
- Exception process: Track exceptions in architecture decision log with quarterly review