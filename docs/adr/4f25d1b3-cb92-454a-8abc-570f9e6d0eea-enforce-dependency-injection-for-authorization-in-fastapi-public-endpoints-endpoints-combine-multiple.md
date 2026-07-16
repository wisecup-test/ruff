# Enforce Dependency Injection for Authorization in FastAPI Public Endpoints: Endpoints Combine Multiple

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- FastAPI endpoints in the codebase use dependency injection via Depends() and Security() to inject authorization context into route handlers
- The pattern appears in test fixtures for the ruff_linter crate, specifically testing FastAPI authorization patterns (FAST002_0.py)
- Multiple endpoint definitions demonstrate consistent placement of authorization dependencies (get_current_user, get_oauth2_user) as function parameters
- The codebase uses FastAPI and Pydantic as core libraries for API contract definition and validation
- Authorization checks are decoupled from business logic through dependency injection rather than inline validation

## Problem Statement

Public API endpoints require consistent authorization enforcement without coupling authorization logic directly to business logic. Without a standardized approach, authorization checks may be inconsistent, difficult to test, or tightly coupled to route handlers, making security audits and policy changes more difficult.

## Decision

1. MAY: Endpoints MAY combine multiple authorization dependencies (e.g., Depends() and Security()) when multiple authorization contexts are required

## Policy Block

- MAY Endpoints MAY combine multiple authorization dependencies (e.g., Depends() and Security()) when multiple authorization contexts are required

In scope:
- All FastAPI route handlers decorated with @app.get, @app.post, or other HTTP method decorators
- Public API endpoints that require user authentication or authorization
- Endpoints using Depends() or Security() for dependency injection
- Test fixtures validating FastAPI authorization patterns

Out of scope:
- Internal utility functions not exposed as HTTP endpoints
- Authorization dependency implementations themselves (e.g., get_current_user function body)
- Non-FastAPI frameworks or custom HTTP handlers
- Public endpoints explicitly designed for anonymous access

Exceptions:
- EXC-001: Endpoint is explicitly designed for anonymous public access with no authorization requirements
- EXC-002: Legacy endpoints during migration period to FastAPI dependency injection pattern

## Rationale

- The evidence shows consistent use of Depends(get_current_user) and Security(get_oauth2_user) across multiple endpoint definitions, indicating an established pattern
- Dependency injection separates authorization concerns from business logic, improving testability and maintainability
- FastAPI's dependency injection system provides a declarative, type-safe approach to authorization that integrates with OpenAPI documentation
- The pattern appears in linter test fixtures (FAST002_0.py), suggesting this is a recognized best practice being enforced through static analysis

## Consequences

Positive:
- Authorization logic is centralized and reusable across multiple endpoints through dependency functions
- Type annotations on authorization parameters provide clear documentation and IDE support
- FastAPI automatically generates OpenAPI security schemes from Security() dependencies
- Authorization dependencies can be easily mocked or overridden in tests without modifying route handlers

Negative:
- Developers must understand FastAPI's dependency injection system to implement authorization correctly
- Complex authorization scenarios may require multiple nested dependencies, increasing cognitive load
- Dependency injection adds a layer of indirection that may obscure authorization flow for newcomers
- Parameter lists can become lengthy when combining authorization, pagination, and business parameters

## Alternatives

- Implement authorization as decorators on route handler functions (rejected)
  Rejected because: Decorators do not integrate with FastAPI's OpenAPI generation and provide less type safety than dependency injection
  When valid: May be appropriate for non-FastAPI frameworks or when OpenAPI integration is not required
- Perform inline authorization checks within route handler function bodies (rejected)
  Rejected because: Couples authorization logic to business logic, reduces reusability, and makes testing more difficult
  When valid: Only acceptable for one-off authorization logic that is truly unique to a single endpoint
- Use middleware for global authorization enforcement (deferred)
  Rejected because: Middleware provides coarse-grained authorization but cannot handle endpoint-specific authorization requirements
  When valid: Complementary approach for global authentication checks before endpoint-specific authorization

## Risks

- Developers may forget to add authorization dependencies to new endpoints, creating security vulnerabilities
  Mitigation: Implement linter rules (like FAST002) to detect missing authorization dependencies and enforce in CI pipeline
  Owner: Security team and engineering team
- Incorrect dependency ordering or optional parameters may cause authorization to be bypassed
  Mitigation: Establish coding standards for parameter ordering and use required (non-default) authorization parameters
  Owner: Engineering team
- Complex dependency chains may create performance overhead or circular dependency issues
  Mitigation: Keep authorization dependencies shallow and use FastAPI's dependency caching for expensive operations
  Owner: Engineering team

## Implementation Notes

- Create reusable authorization dependency functions (e.g., get_current_user, get_oauth2_user) in a shared auth module
- Use FastAPI's Security() for OAuth2/API key schemes and Depends() for custom authorization logic
- Position authorization parameters consistently (recommend as first parameters) across all endpoints for readability
- Document authorization requirements in endpoint docstrings and ensure they align with dependency declarations
- Configure linter rules (e.g., ruff FAST002) to automatically detect endpoints missing authorization dependencies

## Continuation Context


Verify commands:
- grep -r '@app\.(get|post|put|delete|patch)' --include='*.py' | grep -v 'Depends\|Security' | grep -v 'test' || echo 'All endpoints have dependencies'
- ruff check --select FAST002 .
- pytest tests/ -k 'test_authorization' -v

Accept when:
- All public API endpoints declare authorization dependencies using Depends() or Security()
- Linter checks (FAST002) pass with no violations for missing authorization dependencies
- Authorization dependency functions are defined in a centralized auth module and reused across endpoints

## Enforcement

- Verified by: Automated linter checks (ruff FAST002) in CI pipeline
- Verified by: Code review checklist requiring authorization dependency verification
- Verified by: Security audit scanning for endpoints without authorization dependencies
- Violation handling: CI pipeline fails if linter detects endpoints without authorization dependencies
- Violation handling: Code review blocks merge if authorization dependencies are missing or incorrectly implemented
- Violation handling: Security team notified of violations in production code for immediate remediation
- Exception process: Submit exception request to security team with justification for why authorization is not required
- Exception process: Document exception in endpoint docstring and maintain exception registry
- Exception process: Review exceptions quarterly to determine if they can be eliminated