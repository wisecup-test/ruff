# Adopt FastAPI Dependency Injection for Route-Level Security and Parameter Management: Authentication Dependencies Positioned

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- FastAPI routes in the codebase use the Depends() and Security() functions to inject authentication and authorization dependencies at the route handler level
- The pattern appears in test fixtures for the ruff_linter project, specifically testing FastAPI integration patterns (FAST002_0.py)
- Route handlers consistently declare current_user parameters using Depends(get_current_user) to enforce authentication requirements
- The codebase demonstrates integration testing patterns for FastAPI applications with multiple HTTP methods (GET, POST) and route definitions
- Pydantic models are used alongside FastAPI for request/response validation and type safety

## Problem Statement

FastAPI applications require a consistent mechanism to enforce authentication, authorization, and parameter validation across multiple route handlers without duplicating security logic or violating DRY principles. The challenge is to ensure that security concerns are declaratively expressed at the route level while maintaining testability and type safety.

## Decision

1. SHOULD: Authentication dependencies SHOULD be positioned after required path/query parameters but before optional parameters with defaults in function signatures

## Policy Block

- SHOULD Authentication dependencies SHOULD be positioned after required path/query parameters but before optional parameters with defaults in function signatures

In scope:
- FastAPI route handler functions decorated with @app.get(), @app.post(), @app.put(), @app.delete(), or @app.patch()
- Authentication and authorization logic injected via Depends() or Security()
- Integration test fixtures validating FastAPI route behavior
- Pydantic models used for request/response validation in FastAPI contexts

Out of scope:
- Non-FastAPI web frameworks (Flask, Django, etc.)
- Background task processing or async workers outside HTTP request context
- Database access layers or repository patterns (unless directly injected as route dependencies)
- Frontend or client-side code consuming the API

## Rationale

- The evidence shows consistent use of Depends(get_current_user) across multiple route handlers, indicating a standardized pattern for authentication injection
- FastAPI's dependency injection system provides declarative security enforcement that is both testable and self-documenting through function signatures
- The pattern appears in linter test fixtures, suggesting it represents a recognized best practice worth validating programmatically
- Integration with Pydantic enables type-safe parameter validation while maintaining separation of concerns between security, validation, and business logic

## Consequences

Positive:
- Declarative security model makes authentication requirements explicit and visible in route handler signatures
- Dependency injection enables easy mocking and testing of authentication logic without modifying route handlers
- Type hints combined with Depends() provide IDE autocomplete and static analysis support
- Consistent pattern across routes reduces cognitive load and improves code maintainability

Negative:
- Function signatures can become verbose when multiple dependencies are required
- Dependency resolution order may not be immediately obvious to developers unfamiliar with FastAPI
- Testing requires understanding of FastAPI's dependency override mechanism
- Circular dependency issues may arise if dependencies reference each other

## Alternatives

- Use middleware-based authentication that applies globally to all routes (rejected)
  Rejected because: Global middleware lacks the granularity to express per-route security requirements and makes it harder to identify which routes require authentication by reading the code
  When valid: When all routes in an application have identical authentication requirements
- Implement manual authentication checks within each route handler function body (rejected)
  Rejected because: Violates DRY principles, increases code duplication, and makes security logic harder to test and audit
  When valid: Never recommended; included for completeness
- Use decorator-based authentication (e.g., @require_auth) on top of route decorators (deferred)
  Rejected because: Not rejected; represents a valid alternative pattern used in other frameworks
  When valid: When using frameworks that don't support dependency injection or when decorator composition is preferred over parameter injection

## Risks

- Developers may incorrectly position dependency parameters, causing optional parameters to be treated as required or vice versa
  Mitigation: Implement linter rules (like FAST002) to validate parameter ordering in FastAPI route handlers
  Owner: Engineering team, linter maintainers
- Dependency injection may hide authentication logic from developers unfamiliar with FastAPI conventions
  Mitigation: Provide documentation and code examples; ensure dependency callables are well-named (e.g., get_current_user) to indicate their purpose
  Owner: Engineering team, documentation team
- Complex dependency graphs may lead to performance overhead or difficult-to-debug circular dependencies
  Mitigation: Keep dependency trees shallow; use FastAPI's dependency caching; monitor route handler performance
  Owner: Engineering team, platform team

## Implementation Notes

- Define reusable dependency callables (e.g., get_current_user, get_oauth2_user) in a dedicated auth module for consistency
- Use FastAPI's app.dependency_overrides dictionary in tests to mock authentication dependencies without modifying route handlers
- Position Depends() parameters after required path/query parameters but before optional parameters with default values to maintain correct function signature semantics
- Leverage type hints on dependency parameters to enable automatic OpenAPI schema generation and IDE support

## Continuation Context


Verify commands:
- grep -r "@app\.\(get\|post\|put\|delete\|patch\)" --include="*.py" | grep -c "Depends\|Security"
- python -m pytest tests/ -k fastapi -v
- ruff check --select FAST002 .

Accept when:
- All FastAPI route handlers requiring authentication declare Depends() or Security() parameters
- Linter rules (FAST002) pass without violations related to parameter ordering
- Integration tests successfully mock authentication dependencies using app.dependency_overrides

## Enforcement

- Verified by: Automated linter checks (ruff FAST002 rule) in CI pipeline
- Verified by: Code review checklist items for FastAPI route handlers
- Verified by: Integration test coverage for authentication-protected routes
- Violation handling: Linter violations block PR merge until resolved
- Violation handling: Code review feedback requires addition of appropriate Depends() or Security() parameters
- Violation handling: Security audit flags routes lacking authentication dependencies
- Exception process: Public endpoints intentionally lacking authentication must include a comment explaining the security decision
- Exception process: Exception requests reviewed by security team for routes with non-standard authentication patterns
- Exception process: Document approved exceptions in security architecture documentation