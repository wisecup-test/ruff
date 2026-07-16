# Adopt FastAPI with Dependency Injection for HTTP Endpoint Authorization: Security Related Parameters

Status: proposed
Date: 2025-01-20
Deciders: Detection Pipeline (automated)

## Context

- The codebase uses FastAPI as the application framework for defining HTTP endpoints with decorator-based routing (@app.get, @app.post)
- Authorization and authentication concerns are implemented using FastAPI's Depends() and Security() dependency injection mechanisms to inject current_user and oauth2_user parameters
- Pydantic is detected alongside FastAPI, indicating type validation and data modeling are integrated into the request/response cycle
- Multiple endpoints (get_items, do_stuff, get_users, read_items) demonstrate a consistent pattern of placing security dependencies as function parameters
- The pattern separates authentication/authorization logic from business logic through dependency injection rather than inline checks or decorators

## Problem Statement

HTTP endpoints require consistent authentication and authorization enforcement without coupling security logic directly to business logic, while maintaining type safety and enabling testability through dependency injection.

## Decision

1. MUST: Security-related parameters (current_user, oauth2_user) MUST be declared with type annotations and dependency injection, not retrieved inline within endpoint logic

## Policy Block

- MUST Security-related parameters (current_user, oauth2_user) MUST be declared with type annotations and dependency injection, not retrieved inline within endpoint logic

## Rationale

- The evidence shows consistent use of FastAPI's Depends() and Security() across multiple endpoints (get_items, get_users, read_items), indicating an established architectural pattern rather than isolated usage
- Dependency injection separates cross-cutting concerns (authentication, authorization) from business logic, improving testability by allowing mock dependencies
- The pattern enables compile-time type checking through Pydantic and type annotations, reducing runtime errors in security-critical code paths
- FastAPI's automatic OpenAPI documentation generation benefits from explicit dependency declarations, improving API discoverability and client integration

## Consequences

Positive:
- Security logic is centralized in dependency functions (get_current_user, get_oauth2_user), reducing duplication and improving maintainability
- Endpoints remain focused on business logic while security is enforced declaratively through function signatures
- Testing is simplified through dependency override mechanisms, allowing unit tests to inject mock users without authentication infrastructure
- Type safety is enforced at both the framework level (FastAPI) and data model level (Pydantic), catching errors early in development

Negative:
- Developers must understand FastAPI's dependency injection system, increasing the learning curve for team members unfamiliar with the framework
- Complex dependency chains can become difficult to trace and debug when multiple nested dependencies are involved
- Framework coupling is increased, making migration to alternative frameworks more costly
- Performance overhead from dependency resolution may impact high-throughput endpoints, though typically negligible

## Alternatives

- Use decorator-based authorization (e.g., @require_auth) instead of dependency injection (rejected)
  Rejected because: Decorators couple authorization logic more tightly to endpoints, reduce testability through dependency injection, and don't integrate with FastAPI's automatic documentation generation
  When valid: In frameworks without native dependency injection support or when authorization logic is extremely simple and uniform across all endpoints
- Implement inline authentication checks within each endpoint function body (rejected)
  Rejected because: Inline checks lead to code duplication, increase the risk of security vulnerabilities through inconsistent implementation, and make testing more difficult
  When valid: Never recommended for production systems; only acceptable in proof-of-concept or prototype code
- Use middleware-based authentication with request context injection (deferred)
  When valid: When authentication logic must apply globally to all endpoints without exception, or when integrating with legacy authentication systems that expect middleware patterns

## Risks

- Developers may forget to add security dependencies to new endpoints, creating unauthorized access vulnerabilities
  Mitigation: Implement automated security testing that verifies all endpoints require authentication, and use code review checklists to verify dependency injection
  Owner: Engineering team and security reviewers
- Complex dependency chains may create performance bottlenecks or circular dependency issues
  Mitigation: Establish guidelines limiting dependency nesting depth, monitor endpoint response times, and document dependency relationships
  Owner: Engineering team
- Framework-specific patterns may create vendor lock-in, making future migrations costly
  Mitigation: Isolate business logic from framework-specific code, maintain clear boundaries between domain logic and HTTP layer, and document migration considerations
  Owner: Architecture team

## Implementation Notes

- Create reusable dependency functions (get_current_user, get_oauth2_user) in a dedicated auth module to ensure consistency across endpoints
- Document the standard parameter ordering convention for endpoints: security dependencies should appear in a consistent position (recommend last) for readability
- Establish testing patterns that demonstrate how to override dependencies in unit tests using FastAPI's dependency_overrides mechanism
- Create endpoint templates or code snippets that include security dependencies by default to reduce the risk of omission

## Continuation Context


Verify commands:
- grep -r '@app\.(get|post|put|delete|patch)' --include='*.py' | grep -v 'Depends\|Security' && echo 'Found endpoints without dependency injection' || echo 'All endpoints use dependency injection'
- python -m pytest tests/ -k 'test_auth' -v
- grep -r 'def get_.*(' --include='*.py' | grep -E '(current_user|oauth2_user)' | grep -v 'Depends\|Security' && echo 'Found inline auth checks' || echo 'No inline auth checks detected'

Accept when:
- All HTTP endpoints defined with FastAPI decorators include at least one security-related dependency (Depends or Security)
- Authentication and authorization logic is centralized in dependency functions, not duplicated across endpoint bodies
- Unit tests successfully override security dependencies to test endpoints without requiring full authentication infrastructure

## Enforcement

- Verified by: Automated security tests in CI pipeline that verify all endpoints require authentication
- Verified by: Code review checklist requiring verification of security dependencies on new endpoints
- Verified by: Static analysis tools scanning for endpoint definitions without Depends() or Security() parameters
- Violation handling: CI pipeline fails if security tests detect unauthenticated endpoints
- Violation handling: Pull requests are blocked until security dependencies are added to all new endpoints
- Violation handling: Security team is notified of violations detected in production code for immediate remediation
- Exception process: Public endpoints (health checks, documentation) may be exempted through explicit documentation in code comments and architecture decision log
- Exception process: Exceptions require security team approval and must include compensating controls
- Exception process: All exceptions are tracked in a security exceptions register with periodic review