# Adopt Dependency Injection for Authorization in FastAPI Endpoints: Endpoint Handlers Not

Status: proposed
Date: 2025-01-17
Deciders: Detection Pipeline (automated)

## Context

- FastAPI endpoints require authorization checks to control access to protected resources
- The codebase uses FastAPI's Depends() and Security() mechanisms to inject authorization dependencies into route handlers
- Authorization logic is separated from business logic through dependency injection, allowing reusable authorization functions like get_current_user and get_oauth2_user
- Multiple endpoints demonstrate consistent placement of authorization dependencies as function parameters, establishing a pattern across the API surface
- The pattern appears in test fixtures for the ruff_linter project, indicating this is a recognized and tested authorization approach

## Problem Statement

API endpoints need a consistent, testable, and maintainable mechanism to enforce authorization requirements without coupling authorization logic directly to business logic, while ensuring that authorization checks cannot be accidentally bypassed.

## Decision

1. MUST_NOT: Endpoint handlers MUST NOT implement authorization logic directly within the function body; authorization MUST be delegated to dependency functions

## Policy Block

- MUST_NOT Endpoint handlers MUST NOT implement authorization logic directly within the function body; authorization MUST be delegated to dependency functions

In scope:
- All FastAPI route handlers decorated with @app.get, @app.post, @app.put, @app.delete, or similar HTTP method decorators
- Endpoints that access user-specific resources or perform operations requiring authentication
- API routes that enforce role-based access control or permission checks

Out of scope:
- Public endpoints that explicitly require no authentication
- Internal utility functions not exposed as HTTP endpoints
- Middleware-level authentication that applies globally rather than per-endpoint
- Background tasks or scheduled jobs that do not serve HTTP requests

Exceptions:
- EXC-001: Public health check or status endpoints that must remain accessible without authentication

## Rationale

- The evidence shows consistent use of Depends(get_current_user) and Security(get_oauth2_user) across multiple endpoint definitions, demonstrating an established pattern for authorization injection
- Dependency injection separates authorization concerns from business logic, improving testability by allowing authorization functions to be mocked or replaced in tests
- The pattern leverages FastAPI's native dependency injection system, which automatically resolves dependencies before executing endpoint handlers, ensuring authorization checks cannot be bypassed
- Type annotations on authorization parameters (e.g., User = Depends(get_current_user)) provide compile-time safety and IDE support for authorization contracts

## Consequences

Positive:
- Authorization logic is centralized in reusable dependency functions, reducing code duplication across endpoints
- Endpoints are easier to test because authorization dependencies can be overridden using FastAPI's dependency override mechanism
- Authorization requirements are explicit and visible in endpoint signatures, improving code readability and security auditing
- FastAPI automatically handles dependency resolution and error responses when authorization fails

Negative:
- Developers must understand FastAPI's dependency injection system to correctly implement authorization
- Authorization logic is separated from endpoint handlers, requiring navigation to dependency function definitions to understand full authorization behavior
- Complex authorization scenarios may require nested dependencies or multiple dependency parameters, increasing signature complexity
- Testing requires familiarity with FastAPI's dependency override patterns to properly mock authorization

## Alternatives

- Implement authorization checks directly within endpoint handler function bodies (rejected)
  Rejected because: Couples authorization logic to business logic, making code harder to test and reuse; increases risk of inconsistent authorization implementations across endpoints
  When valid: Never recommended for FastAPI applications; dependency injection is the idiomatic approach
- Use middleware for global authorization enforcement (rejected)
  Rejected because: Middleware applies authorization uniformly across all endpoints, lacking the granularity needed for per-endpoint authorization requirements; does not support different authorization levels for different routes
  When valid: Appropriate for global authentication (verifying token presence) but not for endpoint-specific authorization (checking permissions)
- Use decorators to wrap endpoint functions with authorization logic (rejected)
  Rejected because: Decorators are less idiomatic in FastAPI and do not integrate with the framework's dependency injection system; harder to override in tests compared to Depends()
  When valid: May be appropriate for non-FastAPI Python web frameworks that lack native dependency injection

## Risks

- Developers may forget to add authorization dependencies to new endpoints, leaving them unprotected
  Mitigation: Implement linting rules (e.g., using ruff or custom AST checks) to detect endpoints missing authorization dependencies; require code review checklist item for authorization verification
  Owner: Security team and engineering team
- Authorization dependency functions may contain bugs or be incorrectly implemented, creating security vulnerabilities
  Mitigation: Require comprehensive unit tests for all authorization dependency functions; conduct security-focused code reviews for authorization logic changes
  Owner: Security team
- Dependency injection overhead may impact performance for high-throughput endpoints
  Mitigation: Profile endpoint performance and optimize authorization dependency functions; consider caching user lookups or token validation results within request scope
  Owner: Engineering team

## Implementation Notes

- Create a centralized module (e.g., dependencies.py or auth.py) containing all authorization dependency functions for easy discovery and maintenance
- Use descriptive names for authorization dependencies that clearly indicate their purpose (e.g., get_current_user, require_admin_role, verify_resource_ownership)
- Document authorization dependency functions with docstrings explaining what they validate and what exceptions they raise on authorization failure
- Consider creating higher-level authorization dependencies that compose lower-level ones for complex authorization scenarios (e.g., get_current_admin_user that depends on get_current_user)

## Continuation Context


Verify commands:
- grep -r "@app\.(get|post|put|delete|patch)" --include="*.py" | grep -v "Depends\|Security" | grep -v "test_" | grep -v "#" || echo "All endpoints use authorization dependencies"
- python -m pytest tests/ -k "auth" -v
- ruff check --select FAST002 crates/ruff_linter/resources/test/fixtures/fastapi/

Accept when:
- All protected FastAPI endpoints include at least one Depends() or Security() parameter for authorization
- Authorization dependency functions are defined in a centralized location and have corresponding unit tests
- Linting passes with no violations of authorization dependency requirements (e.g., FAST002 rule)

## Enforcement

- Verified by: Static analysis using ruff linter with FAST002 rule enabled to detect missing authorization dependencies
- Verified by: Code review checklist requiring verification of authorization dependencies on all new or modified endpoints
- Verified by: Automated security scanning in CI pipeline to identify unprotected endpoints
- Violation handling: CI pipeline fails if ruff detects endpoints missing authorization dependencies
- Violation handling: Code review blocks merge until authorization dependencies are added or explicit exception is documented
- Violation handling: Security team conducts quarterly audits of endpoints to identify authorization gaps
- Exception process: Developer documents why endpoint does not require authorization in endpoint docstring and code comments
- Exception process: Security team reviews and approves exception through pull request review
- Exception process: Exception is recorded in security documentation with justification and approval date