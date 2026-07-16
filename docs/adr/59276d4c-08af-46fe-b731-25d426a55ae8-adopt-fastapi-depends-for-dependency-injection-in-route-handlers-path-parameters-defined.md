# Adopt FastAPI Depends for Dependency Injection in Route Handlers: Path Parameters Defined

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is always active for all FastAPI route handler implementations within the codebase.

## Context

- FastAPI route handlers require a mechanism to inject dependencies such as authentication, validation, database connections, and business logic components without coupling handlers to concrete implementations.
- The codebase demonstrates multiple route definitions using @app.get decorators with path parameters (thing_id, isbn, author/title) that need access to shared dependencies and validation logic.
- Pydantic BaseModel classes are used for request validation (PydanticParams with my_id: int), requiring integration between validation and dependency injection mechanisms.
- Async route handlers (async def) are the standard pattern, necessitating a dependency injection approach compatible with Python's async/await concurrency model.
- The detection of Depends usage across route handlers with varying dependency functions (something_else, takes_thing_id, unknown_unresolved) indicates an established pattern for decoupling business rules from route definitions.

## Problem Statement

Route handlers in FastAPI applications must access business logic, validation rules, authorization models, and external dependencies without creating tight coupling between HTTP layer concerns and domain logic. Without a standardized dependency injection mechanism, route handlers become difficult to test, reuse, and maintain as business rules evolve independently of API contracts.

## Decision

1. MUST: Path parameters defined in route decorators (e.g., {thing_id}, {isbn}) MUST NOT be duplicated in Depends() dependency functions unless the dependency explicitly requires access to those parameters.

## Policy Block

- MUST Path parameters defined in route decorators (e.g., {thing_id}, {isbn}) MUST NOT be duplicated in Depends() dependency functions unless the dependency explicitly requires access to those parameters.

In scope:
- All FastAPI route handlers decorated with @app.get, @app.post, @app.put, @app.delete, @app.patch
- Dependency functions that provide business logic, validation, authentication, authorization, or external service access
- Pydantic validation models used in conjunction with route handlers
- Async and sync route handler implementations

Out of scope:
- Non-FastAPI web frameworks or HTTP libraries
- Standalone business logic functions not used as route dependencies
- Background tasks or scheduled jobs that do not serve HTTP requests
- Static utility functions that have no request-scoped state

Exceptions:
- EXC-001: Simple route handlers that return static responses or perform trivial operations with no business logic dependencies
- EXC-002: Prototype or experimental endpoints marked explicitly as temporary implementations

## Rationale

- The IR evidence shows consistent usage of Depends() across multiple route handlers with different dependency functions (something_else, takes_thing_id), indicating an established architectural pattern for separating concerns.
- FastAPI's Depends() mechanism provides automatic dependency resolution, request-scoped lifecycle management, and testability through dependency override capabilities, aligning with the detected pattern of framework.di.detected.
- The presence of Pydantic validation models (BaseModel, PydanticParams) alongside Depends() usage demonstrates integration between validation and dependency injection for encoding business rules.
- The pattern enables business rules to evolve independently of API contracts, as dependencies can be modified or replaced without changing route handler signatures or HTTP interface definitions.

## Consequences

Positive:
- Route handlers become testable through dependency injection, allowing mock dependencies to be injected during unit and integration testing.
- Business logic is decoupled from HTTP layer concerns, enabling reuse of validation and authorization logic across multiple endpoints.
- FastAPI automatically generates OpenAPI documentation that includes dependency requirements, improving API discoverability and client integration.
- Request-scoped dependency lifecycle management prevents resource leaks and enables efficient sharing of dependencies within a single request context.

Negative:
- Dependency injection adds indirection that can make code flow harder to trace for developers unfamiliar with FastAPI's dependency resolution mechanism.
- Complex dependency graphs with nested Depends() calls can create performance overhead during request processing if not carefully designed.
- Debugging dependency resolution failures requires understanding FastAPI's internal dependency injection system, increasing cognitive load.
- Over-reliance on dependency injection can lead to excessive abstraction where simple direct function calls would be more appropriate.

## Alternatives

- Direct instantiation of business logic classes within route handler bodies (rejected)
  Rejected because: Creates tight coupling between route handlers and concrete implementations, making testing difficult and preventing dependency reuse across endpoints. The IR evidence shows deliberate use of Depends() to avoid this anti-pattern.
  When valid: Only for trivial handlers with no business logic or external dependencies
- Global singleton instances imported at module level (rejected)
  Rejected because: Prevents request-scoped lifecycle management and makes testing impossible without global state manipulation. Does not support the async concurrency model detected in the evidence.
  When valid: For truly stateless utility functions with no request context requirements
- Manual dependency passing through middleware or context objects (rejected)
  Rejected because: Requires boilerplate code in every route handler and loses FastAPI's automatic OpenAPI documentation generation. The detected pattern shows preference for declarative dependency injection over imperative approaches.
  When valid: When dependencies must be shared across non-FastAPI components or when framework-agnostic code is required

## Risks

- Developers may create circular dependencies between dependency functions, causing FastAPI to fail at startup or runtime with cryptic error messages.
  Mitigation: Implement dependency graph validation in CI pipeline and provide clear documentation on dependency design patterns. Use type hints consistently to enable static analysis of dependency relationships.
  Owner: Engineering team
- Overuse of Depends() for simple operations can create unnecessary abstraction layers that reduce code readability and maintainability.
  Mitigation: Establish clear guidelines for when Depends() is required versus when direct function calls are appropriate. Code review process should flag excessive abstraction.
  Owner: Tech leads
- Dependency functions that perform expensive operations (database queries, external API calls) without proper caching can degrade request performance.
  Mitigation: Use FastAPI's dependency caching mechanisms and implement monitoring for dependency execution time. Document performance characteristics of all dependency functions.
  Owner: Engineering team

## Implementation Notes

- Define dependency functions in separate modules organized by domain concern (auth, validation, data access) to maintain clear separation of business rules from route definitions.
- Use type hints consistently on dependency functions and route handler parameters to enable FastAPI's automatic validation and OpenAPI schema generation.
- For dependencies that require cleanup (database connections, file handles), use yield-based dependencies to ensure proper resource management across request lifecycle.
- Document the purpose and requirements of each dependency function, including any path parameters or query parameters it expects to receive from the route context.
- Leverage FastAPI's dependency override mechanism in test suites to inject mock implementations, enabling isolated testing of route handlers without external dependencies.

## Continuation Context


Verify commands:
- grep -r "@app\.\(get\|post\|put\|delete\|patch\)" --include="*.py" | xargs grep -L "Depends" | wc -l
- python -c "import ast; import sys; [print(f) for f in sys.argv[1:] if any(isinstance(n, ast.AsyncFunctionDef) for n in ast.walk(ast.parse(open(f).read())))]" $(find . -name "*.py" -path "*/routes/*")
- ruff check --select FAST003 crates/ruff_linter/resources/test/fixtures/fastapi/

Accept when:
- All FastAPI route handlers use Depends() for injecting business logic, validation, and external dependencies, with zero route handlers containing direct instantiation of business logic classes.
- Dependency functions are organized in separate modules with clear naming conventions and type hints, enabling automatic OpenAPI documentation generation.
- Test suites demonstrate use of FastAPI's dependency override mechanism to inject mocks, with test coverage exceeding 80% for route handlers.

## Enforcement

- Verified by: Automated linting with ruff FAST003 rule to detect FastAPI route handlers with missing or incorrect Depends() usage
- Verified by: Code review checklist requiring verification that new route handlers use Depends() for all business logic dependencies
- Verified by: CI pipeline static analysis to detect direct imports of business logic modules within route handler files
- Violation handling: CI pipeline fails if ruff FAST003 violations are detected in route handler files
- Violation handling: Pull requests with route handlers lacking proper dependency injection are blocked until corrected
- Violation handling: Quarterly architecture reviews identify and refactor legacy route handlers that do not follow the dependency injection pattern
- Exception process: Developer documents exception rationale in route handler docstring with reference to EXC-001 or EXC-002
- Exception process: Tech lead reviews and approves exception during code review, ensuring it meets documented criteria
- Exception process: Exceptions are tracked in architecture decision log and reviewed quarterly for potential refactoring opportunities