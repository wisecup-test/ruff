# Enforce Domain Model Validation Through Declarative Field Definitions: Domain Models Define

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- Validation logic is consistently implemented through declarative field definitions in domain models using BaseModel subclasses with typed field declarations (StringField, BooleanField, CharField) across multiple test fixtures
- The codebase demonstrates validation patterns in both Django ORM models (django.db.models) and Pydantic models (pydantic.BaseModel), indicating a cross-framework approach to domain validation
- FastAPI integration patterns show domain models serving as both request/response contracts and validation boundaries, with response_model parameters enforcing type safety at API boundaries
- Evidence shows validation occurring at multiple architectural layers: data modeling (Django models), API contracts (FastAPI endpoints), and dependency injection (Depends() with parameter validation)

## Problem Statement

Without standardized domain validation patterns, input validation logic becomes scattered across controllers, services, and data access layers, creating security vulnerabilities, inconsistent error handling, and maintenance burden. The codebase requires a consistent approach to validate data at domain boundaries using declarative field definitions that can be verified statically and enforced at runtime.

## Decision

1. MUST: Domain models MUST define validation constraints through declarative field definitions using typed field classes (StringField, CharField, BooleanField) or type annotations with validation metadata

## Policy Block

- MUST Domain models MUST define validation constraints through declarative field definitions using typed field classes (StringField, CharField, BooleanField) or type annotations with validation metadata

In scope:
- All domain models representing business entities with validation requirements
- API request and response models in FastAPI endpoints
- Django ORM models with user-supplied data fields
- Pydantic BaseModel subclasses used for data transfer objects
- Dependency injection parameter classes used with Depends()

Out of scope:
- Internal data structures not exposed to external inputs
- Configuration classes loaded from trusted sources
- Test fixtures and mock objects
- Temporary data structures with lifetimes contained within a single function

Exceptions:
- EXC-001: Legacy models in migration paths where immediate refactoring would break existing API contracts

## Rationale

- Evidence from 4 files shows consistent use of BaseModel subclasses with declarative field definitions (StringField, CharField, BooleanField) for domain validation, indicating an established pattern with 92.58% confidence
- FastAPI integration patterns demonstrate validation enforcement at API boundaries through response_model parameters, preventing invalid data from reaching business logic layers
- Cross-framework consistency between Django models and Pydantic models suggests intentional architectural choice to centralize validation logic in domain models rather than controllers or services
- Detection of duplicate field definitions (PIE794 violations) and field ordering issues (DJ012 violations) indicates active linting enforcement of validation pattern quality

## Consequences

Positive:
- Validation logic is centralized in domain models, making security constraints explicit and auditable
- Static type checking and linting tools can verify validation patterns at development time, catching errors before runtime
- API contracts are self-documenting through typed field definitions, improving developer experience and reducing integration errors
- Framework-provided validation errors are consistent and structured, simplifying error handling in client applications

Negative:
- Complex validation logic requiring multiple field interactions may be awkward to express through declarative field definitions alone
- Framework coupling increases as domain models depend on BaseModel or models.Model base classes, complicating migration to alternative frameworks
- Performance overhead from validation execution on every model instantiation may impact high-throughput scenarios
- Learning curve for developers unfamiliar with declarative validation patterns and framework-specific field types

## Alternatives

- Implement validation logic in service layer methods using explicit conditional checks and raise statements (rejected)
  Rejected because: Scatters validation logic across multiple service classes, making security constraints difficult to audit and maintain; validation errors would lack consistent structure
  When valid: May be appropriate for complex cross-entity validation rules that cannot be expressed at the model level
- Use JSON Schema definitions separate from domain models with runtime validation middleware (rejected)
  Rejected because: Creates synchronization burden between schema definitions and domain models; loses static type checking benefits; evidence shows preference for framework-integrated validation
  When valid: Appropriate when domain models must remain framework-agnostic or when validation schemas need to be dynamically loaded
- Implement custom validation decorators on model methods for fine-grained control (deferred)
  Rejected because: Not rejected; could complement declarative field validation for complex scenarios
  When valid: Useful for validation logic requiring database queries, external service calls, or multi-field constraints

## Risks

- Developers may bypass validation by directly instantiating models with construct() or similar framework escape hatches, creating security vulnerabilities
  Mitigation: Implement linting rules to detect unsafe model instantiation patterns; conduct code review training on validation bypass risks; add runtime assertions in critical paths
  Owner: Security team and engineering team
- Duplicate field definitions (as detected in PIE794 violations) create ambiguous validation behavior where the effective validation rules are unclear
  Mitigation: Enable PIE794 linting rule in CI pipeline to prevent duplicate field definitions; add pre-commit hooks to catch violations before code review
  Owner: Engineering team
- Framework-specific validation behavior differences between Django and Pydantic may create inconsistent validation semantics across the codebase
  Mitigation: Document validation behavior differences in architecture guidelines; create shared validation utilities for common patterns; establish testing standards for validation edge cases
  Owner: Architecture team

## Implementation Notes

- Use Pydantic BaseModel for API contracts and data transfer objects; use Django models.Model for ORM entities with database persistence
- Place all field definitions at the top of the class body before Meta classes, methods, and properties to maintain consistent structure (enforced by DJ012 linting rule)
- Avoid duplicate field definitions within the same model class; if field behavior needs to be extended, use property decorators with custom getters/setters instead
- When defining FastAPI endpoints, always specify response_model parameter with the appropriate domain model class to enforce validation on responses
- For dependency injection with Depends(), create dedicated parameter classes inheriting from BaseModel rather than using primitive types to ensure validation occurs before handler execution

## Continuation Context


Verify commands:
- grep -r 'class.*BaseModel' --include='*.py' | grep -v test | wc -l
- ruff check --select PIE794,DJ012 .
- grep -r 'response_model=' --include='*.py' | grep -E '@app\.(get|post|put|delete)' | wc -l
- grep -r 'Depends(' --include='*.py' | grep -v 'str.*Depends' | wc -l

Accept when:
- All domain models exposed to external inputs inherit from validation-capable base classes (BaseModel or models.Model)
- Linting checks for PIE794 (duplicate fields) and DJ012 (field ordering) pass in CI pipeline
- At least 90% of FastAPI endpoints with request/response bodies specify response_model parameters
- No instances of primitive-type parameters in Depends() calls where domain models would be appropriate

## Enforcement

- Verified by: Automated linting in CI pipeline using ruff with PIE794 and DJ012 rules enabled
- Verified by: Code review checklist requiring validation pattern verification for all new domain models
- Verified by: Static type checking with mypy or pyright to verify BaseModel inheritance and field type annotations
- Violation handling: CI pipeline fails on linting violations (PIE794, DJ012) preventing merge to main branch
- Violation handling: Code review process requires explicit justification and architecture team approval for models without declarative validation
- Violation handling: Security review triggered for any code bypassing validation through unsafe instantiation patterns
- Exception process: Submit exception request to architecture review board with documented justification and migration plan
- Exception process: Document exception in model docstring with EXC-001 reference and target remediation date
- Exception process: Schedule quarterly review of all active exceptions to track migration progress