# Adopt FastAPI Path Parameter Validation with Pydantic Models: Fastapi Route Handlers

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Context

- FastAPI route handlers define path parameters using decorator syntax (@app.get) with URL templates containing parameter placeholders in curly braces
- Path parameters are extracted from URLs and validated through dependency injection using the Depends() mechanism, enabling separation of validation logic from handler implementation
- Pydantic BaseModel classes provide declarative schema definitions for request validation, with type annotations enforcing runtime type checking
- The codebase demonstrates multiple path parameter patterns including simple parameters, ISBN-prefixed parameters, path-type parameters with optional whitespace, and multi-segment parameters
- Async route handlers coordinate with dependency injection to validate inputs before handler execution, establishing a validation boundary at the API entry point

## Problem Statement

API endpoints require consistent validation of path parameters to prevent invalid data from reaching business logic, while maintaining separation between routing configuration, validation rules, and handler implementation. Without standardized validation patterns, each endpoint may implement ad-hoc validation leading to inconsistent error handling and security vulnerabilities.

## Decision

1. MUST: All FastAPI route handlers MUST declare path parameters using the @app.get() decorator syntax with URL template placeholders in curly braces

## Policy Block

- MUST All FastAPI route handlers MUST declare path parameters using the @app.get() decorator syntax with URL template placeholders in curly braces

In scope:
- All FastAPI route handlers accepting path parameters
- Dependency injection functions used for parameter validation
- Pydantic BaseModel classes defining validation schemas
- Async route handlers coordinating with validation dependencies

Out of scope:
- Query parameters and request body validation (covered by separate patterns)
- Business logic validation beyond input schema conformance
- Response serialization and validation
- Authentication and authorization logic

Exceptions:
- EXC-001: Simple endpoints with no validation requirements beyond basic type conversion

## Rationale

- The IR evidence shows consistent use of FastAPI decorator syntax (@app.get) with path parameter templates across 5 distinct route patterns, indicating established routing conventions
- Detection of Pydantic BaseModel classes (PydanticParams with typed fields) alongside Depends() usage demonstrates separation of validation concerns from handler implementation
- The presence of async route handlers (read_thing, default, single, double, unknown_1) coordinating with dependency injection establishes a pattern for validation boundaries at API entry points
- Multiple path parameter patterns (simple, ISBN-prefixed, path-type, multi-segment) indicate the need for flexible validation strategies while maintaining consistent framework usage

## Consequences

Positive:
- Declarative validation schemas using Pydantic provide automatic type checking, serialization, and documentation generation
- Dependency injection separates validation logic from business logic, improving testability and reusability
- FastAPI automatically generates OpenAPI documentation from path parameter definitions and Pydantic models
- Async handler support enables efficient I/O coordination without blocking

Negative:
- Dependency injection adds complexity for simple endpoints that require minimal validation
- Pydantic model definitions create additional code artifacts that must be maintained alongside route handlers
- Async/await syntax requires understanding of Python concurrency model and may complicate error handling
- Framework coupling to FastAPI and Pydantic makes migration to alternative frameworks more difficult

## Alternatives

- Use Flask with manual validation in route handlers (rejected)
  Rejected because: Lacks automatic validation, type checking, and OpenAPI documentation generation; requires manual error handling for each endpoint
  When valid: For simple applications with minimal validation requirements where FastAPI dependencies are undesirable
- Use Django REST Framework with serializers for validation (rejected)
  Rejected because: Heavier framework with more opinionated structure; lacks native async support and automatic OpenAPI generation from type hints
  When valid: For applications requiring Django ORM integration and traditional request/response cycle
- Implement custom validation decorators without Pydantic (rejected)
  Rejected because: Requires maintaining custom validation infrastructure; loses Pydantic's type safety, serialization, and documentation benefits
  When valid: For specialized validation requirements not supported by Pydantic's validation model

## Risks

- Complex dependency injection chains may create implicit coupling and make request flow difficult to trace
  Mitigation: Limit dependency nesting depth to 2-3 levels; document dependency graphs for complex endpoints; use explicit type hints for all Depends() calls
  Owner: Engineering team
- Pydantic validation errors may expose internal schema details in error responses
  Mitigation: Implement custom exception handlers to sanitize validation error messages before returning to clients; log full validation errors internally
  Owner: Security team
- Async handler misuse (blocking I/O in async functions) may degrade performance
  Mitigation: Establish code review guidelines for async/await usage; use linting tools to detect blocking calls in async contexts; provide async training for team
  Owner: Engineering team

## Implementation Notes

- Define Pydantic models in a dedicated validation module (e.g., api/validators.py) to promote reuse across endpoints
- Use FastAPI's automatic dependency caching to avoid redundant validation when the same dependency is used multiple times in a request
- Leverage Pydantic's Field() for additional validation constraints (min/max values, regex patterns, custom validators) beyond basic type checking
- Document complex path parameter patterns (e.g., ISBN prefixes, multi-segment paths) with examples in endpoint docstrings

## Continuation Context


Verify commands:
- grep -r '@app\.get\|@app\.post\|@app\.put\|@app\.delete' --include='*.py' | grep -E '\{[a-zA-Z_][a-zA-Z0-9_]*\}'
- grep -r 'class.*BaseModel' --include='*.py' | wc -l
- grep -r 'Depends(' --include='*.py' | wc -l
- python -m pytest tests/ -k 'test_path_param' -v

Accept when:
- All route handlers with path parameters use @app decorator syntax with curly-brace placeholders
- At least one Pydantic BaseModel class exists for validation and at least one Depends() usage is present
- Path parameter validation tests pass with 100% coverage for defined routes

## Enforcement

- Verified by: CI pipeline runs grep-based pattern checks to verify decorator usage and Pydantic model presence
- Verified by: Code review checklist includes verification of path parameter validation patterns
- Verified by: Automated tests validate that invalid path parameters return appropriate 422 validation errors
- Violation handling: CI build fails if route handlers lack proper decorator syntax or validation models
- Violation handling: Code review blocks merge if validation patterns are not followed without documented exception
- Violation handling: Runtime validation errors are logged and monitored; repeated validation failures trigger investigation
- Exception process: Submit exception request to tech lead with justification for deviation from standard pattern
- Exception process: Document approved exceptions in endpoint docstring with EXC-ID reference
- Exception process: Review exceptions quarterly to determine if pattern should be updated