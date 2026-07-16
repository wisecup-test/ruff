# Validate Path Parameters Through Dependency Injection in FastAPI Authorization: Path Parameters Used

Status: proposed
Date: 2025-01-10
Deciders: Detection Pipeline (automated)

## Context

- FastAPI endpoints expose path parameters (thing_id, isbn, author, title) that require validation before authorization decisions
- The Depends() dependency injection mechanism coordinates parameter extraction with validation logic in async endpoint handlers
- Pydantic BaseModel classes (PydanticParams) enforce type constraints and structural validation on incoming parameters
- Multiple endpoints demonstrate path parameter patterns including simple paths, prefixed paths (isbn-{isbn}), typed paths ({thing_id:path}), and multi-segment paths ({author}/{title})

## Problem Statement

FastAPI path parameters extracted from URLs must be validated and potentially transformed before authorization logic executes, but the framework provides multiple mechanisms (direct parameter binding, Depends() injection, Pydantic models) without clear guidance on which approach ensures both type safety and authorization context availability.

## Decision

1. MUST: Path parameters used in authorization decisions MUST be validated through Pydantic BaseModel classes or explicit Depends() functions before authorization checks execute

## Policy Block

- MUST Path parameters used in authorization decisions MUST be validated through Pydantic BaseModel classes or explicit Depends() functions before authorization checks execute

In scope:
- All FastAPI async endpoint handlers decorated with @app.get, @app.post, @app.put, @app.delete that extract path parameters
- Dependency injection functions using Depends() that participate in authorization workflows
- Pydantic BaseModel classes used for parameter validation in authorization contexts

Out of scope:
- Query parameters and request body validation (covered by separate validation policies)
- Static endpoints without path parameters
- Internal function calls that do not participate in HTTP request handling

Exceptions:
- EXC-001: Path parameters are used only for logging or metrics and do not influence authorization decisions

## Rationale

- The evidence shows consistent use of Depends() with functions like takes_thing_id and something_else across multiple endpoint patterns, indicating a deliberate coordination between parameter extraction and validation
- Pydantic BaseModel (PydanticParams with my_id: int field) demonstrates type-safe validation integrated with FastAPI's dependency injection system
- Multiple path parameter patterns (simple, prefixed, typed, multi-segment) require a unified validation approach to prevent authorization bypass through malformed inputs
- The async endpoint handlers (read_thing, single, default, double) show that validation must complete before authorization logic executes in the concurrency model

## Consequences

Positive:
- Type-safe parameter validation prevents authorization decisions based on malformed or unexpected input types
- Dependency injection creates testable, composable validation chains that can be reused across endpoints
- Pydantic integration provides automatic OpenAPI documentation of parameter constraints
- Clear separation between parameter extraction, validation, and authorization logic improves code maintainability

Negative:
- Additional boilerplate required for each endpoint to wire up dependency injection functions
- Debugging dependency chains can be complex when validation failures occur deep in the injection hierarchy
- Performance overhead from multiple dependency resolution steps before authorization logic executes
- Learning curve for developers unfamiliar with FastAPI's dependency injection system

## Alternatives

- Direct path parameter binding without Depends() - validate parameters directly in endpoint function body (rejected)
  Rejected because: Couples validation logic to endpoint implementation, prevents reuse, and makes testing authorization logic in isolation difficult
  When valid: Simple endpoints with no authorization requirements or single-use validation logic
- Middleware-based parameter validation - validate all path parameters in global middleware before routing (rejected)
  Rejected because: Cannot express endpoint-specific validation rules and loses type safety benefits of Pydantic integration
  When valid: Cross-cutting validation rules that apply uniformly to all endpoints (e.g., character encoding checks)
- Custom decorator pattern - wrap endpoints with @validate_params decorator (deferred)
  Rejected because: null
  When valid: May be reconsidered if dependency injection proves too verbose or if migration from legacy codebase requires gradual adoption

## Risks

- Developers may bypass validation by accessing request.path_params directly instead of using dependency injection
  Mitigation: Code review checklist item to verify all path parameter access goes through Depends(); linting rule to flag direct path_params access in authorization code
  Owner: Security team and code review process
- Complex dependency chains may introduce subtle ordering bugs where authorization checks execute before validation completes
  Mitigation: Establish clear naming convention (validate_* prefix) for validation dependencies and require they appear first in Depends() parameter lists; add integration tests verifying validation-before-authorization order
  Owner: Engineering team
- Unresolved or unknown dependencies (unknown_unresolved, unknown_not_function, unknown_imported) may silently fail validation
  Mitigation: Static analysis to detect unresolved Depends() references; runtime validation that all dependencies are callable; comprehensive test coverage of dependency resolution
  Owner: Platform team

## Implementation Notes

- Create reusable validation dependency functions in a shared authorization module (e.g., auth/dependencies.py) that can be imported across endpoints
- Use Pydantic BaseModel classes for complex parameter validation with multiple fields; use simple Depends() functions for single-parameter validation
- Document the dependency chain in endpoint docstrings, especially when multiple Depends() calls are composed
- Implement custom exception handlers for Pydantic ValidationError to return consistent 400 Bad Request responses with clear error messages

## Continuation Context


Verify commands:
- grep -r '@app\.(get|post|put|delete).*{.*}' --include='*.py' | xargs -I {} sh -c 'grep -L "Depends(" {}'
- python -m pytest tests/test_authorization.py -k 'test_path_param_validation' -v
- ruff check --select FAST003 crates/ruff_linter/resources/test/fixtures/fastapi/

Accept when:
- All FastAPI endpoints with path parameters used in authorization have corresponding Depends() declarations
- Pydantic validation tests pass for all parameter models used in authorization contexts
- No direct access to request.path_params found in authorization code paths

## Enforcement

- Verified by: Ruff linter rule FAST003 checks for path parameter validation patterns in FastAPI endpoints
- Verified by: Code review checklist requires verification of Depends() usage for all path parameters in authorization flows
- Verified by: Integration test suite validates that malformed path parameters are rejected before authorization logic executes
- Violation handling: CI pipeline fails if Ruff detects missing validation dependencies on endpoints with path parameters
- Violation handling: Pull requests blocked until code review confirms proper dependency injection for authorization-related parameters
- Violation handling: Runtime monitoring alerts on ValidationError exceptions that occur after authorization checks (indicating validation order violation)
- Exception process: Submit exception request to security team with justification for why path parameter does not require validation
- Exception process: Security team reviews authorization flow to confirm parameter is not used in access control decisions
- Exception process: Approved exceptions documented in endpoint docstring with EXC-001 reference and added to linter ignore list