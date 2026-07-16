# Standardize FastAPI Dependency Injection for Route Parameter Authentication: Fastapi Route Handlers

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- FastAPI routes in the codebase use the Depends() and Security() dependency injection mechanisms to inject authentication and authorization parameters into route handlers
- Multiple route definitions (@app.get, @app.post) demonstrate a consistent pattern of placing current_user parameters with Depends(get_current_user) alongside business logic parameters
- The pattern appears in routes handling items and users resources, indicating cross-cutting authentication concerns are being addressed through framework-level dependency injection
- Route handlers mix authentication dependencies (current_user, some_security_param) with query parameters (skip, limit) in function signatures, creating a unified parameter resolution strategy

## Problem Statement

Without a standardized approach to injecting authentication and authorization context into API route handlers, teams may implement inconsistent security patterns, leading to missed authentication checks, duplicated security logic, and difficulty auditing which endpoints enforce which security requirements.

## Decision

1. MUST: All FastAPI route handlers that require authentication MUST declare a current_user parameter with Depends(get_current_user) or equivalent authentication dependency

## Policy Block

- MUST All FastAPI route handlers that require authentication MUST declare a current_user parameter with Depends(get_current_user) or equivalent authentication dependency

## Rationale

- The evidence shows consistent use of Depends(get_current_user) across multiple route definitions (get_items, get_users, read_items), indicating an established pattern for authentication injection
- FastAPI's dependency injection system provides declarative security that is automatically documented in OpenAPI schemas and enforced at the framework level before route handler execution
- The pattern separates authentication concerns from business logic, allowing security dependencies to be tested, mocked, and modified independently of route implementation
- Using Security() for OAuth2 parameters (some_security_param: str = Security(get_oauth2_user)) enables automatic security scheme documentation and scope validation

## Consequences

Positive:
- Authentication requirements are explicitly declared in route signatures, making security requirements immediately visible during code review
- Framework-level dependency injection ensures authentication logic executes before route handlers, preventing accidental bypass
- OpenAPI documentation automatically reflects security requirements, improving API consumer understanding
- Authentication dependencies can be easily mocked or overridden in testing scenarios using FastAPI's dependency override mechanism

Negative:
- Route handler signatures become longer and more complex when multiple security dependencies are required
- Developers unfamiliar with dependency injection may find the pattern less intuitive than explicit authentication checks
- Debugging authentication failures requires understanding FastAPI's dependency resolution order and error handling
- Circular dependencies between authentication providers and other injected services require careful design to avoid

## Alternatives

- Implement authentication as middleware that sets request.state.user for all routes (rejected)
  Rejected because: Middleware-based authentication applies globally and cannot express per-route security requirements in OpenAPI documentation; dependency injection provides finer-grained control and better documentation
  When valid: When all routes require identical authentication and no route-specific security documentation is needed
- Use decorator-based authentication (@require_auth) on route handler functions (rejected)
  Rejected because: Decorators do not integrate with FastAPI's OpenAPI generation and cannot inject typed user objects into handler parameters; dependency injection provides both authentication and parameter injection
  When valid: In frameworks without built-in dependency injection where decorators are the primary extension mechanism
- Manual authentication checks at the start of each route handler function (rejected)
  Rejected because: Manual checks are error-prone, not automatically documented, and create code duplication across routes; dependency injection centralizes authentication logic and ensures consistent enforcement
  When valid: Never recommended when framework dependency injection is available

## Risks

- Developers may forget to add authentication dependencies to new routes, creating security vulnerabilities
  Mitigation: Implement linting rules (e.g., FAST002) that detect routes missing required authentication dependencies; enforce in CI pipeline
  Owner: Security and Platform Engineering teams
- Complex dependency graphs with authentication providers may create performance overhead or circular dependency issues
  Mitigation: Design authentication dependencies to be lightweight and avoid injecting heavy services; use FastAPI's dependency caching for expensive operations
  Owner: Engineering team
- Inconsistent parameter ordering (authentication before vs. after business parameters) reduces code readability
  Mitigation: Establish and document a consistent parameter ordering convention; enforce through code review and style guides
  Owner: Engineering team

## Implementation Notes

- Create reusable authentication dependency functions (get_current_user, get_oauth2_user) in a central auth module that can be imported across route modules
- Use FastAPI's Security() for OAuth2 and API key schemes to enable automatic security documentation; use Depends() for custom authentication logic
- When routes require optional authentication, use Optional[User] type hints and provide default=None to make the dependency optional
- Leverage FastAPI's app.dependency_overrides in test fixtures to mock authentication dependencies without modifying route code

## Continuation Context


Verify commands:
- grep -r '@app\.(get|post|put|delete|patch)' --include='*.py' | xargs grep -L 'Depends\|Security' | wc -l
- ruff check --select FAST002 crates/ruff_linter/resources/test/fixtures/fastapi/
- python -c "import ast; import sys; [print(f.name) for f in ast.parse(open(sys.argv[1]).read()).body if isinstance(f, ast.FunctionDef) and any(d.id in ['get','post','put','delete'] for d in getattr(f, 'decorator_list', []) if hasattr(d, 'id'))]" <file>

Accept when:
- All authenticated routes declare at least one Depends() or Security() parameter for authentication
- Linting checks (FAST002 or equivalent) pass with zero violations for missing authentication dependencies
- OpenAPI schema generation includes security requirements for all protected endpoints

## Enforcement

- Verified by: Automated linting via ruff or custom AST-based checks in CI pipeline
- Verified by: Code review checklist requiring authentication dependency verification for new routes
- Verified by: Security audit scanning for route handlers without authentication parameters
- Violation handling: CI pipeline fails if linting detects routes missing required authentication dependencies
- Violation handling: Pull requests are blocked until authentication dependencies are added or explicit exemption is documented
- Violation handling: Security team is notified of violations detected in production code
- Exception process: Public or intentionally unauthenticated routes must be documented with a comment explaining why authentication is not required
- Exception process: Exception requests must be approved by security team lead and documented in route docstring
- Exception process: Exempted routes must be tracked in a security exceptions registry with periodic review