# Enforce Domain Model Validation Through BaseModel Inheritance for Public API Contracts: Domain Entities Exposed

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is active for all public API endpoints that accept or return structured data models.

## Context

- Public API endpoints require structured validation of input and output data to ensure contract compliance and prevent invalid data from entering the system
- Multiple test fixtures demonstrate consistent use of BaseModel inheritance (from Pydantic and Django) to define domain entities with typed fields and validation constraints
- FastAPI integration patterns show response_model parameters consistently reference BaseModel-derived classes, establishing a validation boundary at the API layer
- Django model definitions use field declarations (CharField, StringField, BooleanField) that provide both schema definition and validation, with Meta classes defining model metadata
- The pattern appears across 4 files with 92.58% confidence, indicating a systematic approach to domain validation rather than ad-hoc validation logic

## Problem Statement

Public API endpoints must validate incoming requests and outgoing responses to maintain contract integrity, but implementing validation logic directly in endpoint handlers leads to code duplication, inconsistent validation rules, and tight coupling between API layer and validation logic. Without a standardized validation approach, APIs risk accepting malformed data, returning inconsistent responses, and creating maintenance burden as validation rules evolve.

## Decision

1. MUST: All domain entities exposed through public API endpoints MUST inherit from a base validation model class (e.g., BaseModel, models.Model) that provides declarative field definitions and automatic validation

## Policy Block

- MUST All domain entities exposed through public API endpoints MUST inherit from a base validation model class (e.g., BaseModel, models.Model) that provides declarative field definitions and automatic validation

In scope:
- All FastAPI route handlers that accept request bodies or return structured responses
- All Django model classes that represent domain entities exposed through APIs
- Pydantic BaseModel subclasses used for request/response validation
- Field declarations using framework-provided types (CharField, StringField, BooleanField, etc.)

Out of scope:
- Internal service-to-service communication using unstructured formats
- Database query results that are not exposed through public APIs
- Temporary data transfer objects used only within a single module
- Configuration objects and system-level settings

Exceptions:
- EXC-001: API endpoints return simple scalar values (strings, integers, booleans) that do not represent domain entities
- EXC-002: Legacy endpoints require backward compatibility with unvalidated dictionary responses during migration period

## Rationale

- Evidence shows consistent BaseModel inheritance across test fixtures for Pydantic (Item, User, Foo, PydanticParams) and Django (StrBeforeFieldModel, ManagerBeforeField), indicating a standardized validation approach
- FastAPI integration patterns demonstrate response_model usage with BaseModel-derived classes (Item, list[Item], Dict[str, Item]), establishing validation boundaries at the API layer
- Field-level validation through typed declarations (name: str, bar: str, foo: bool) provides compile-time type safety and runtime validation without custom validation code
- The pattern's 92.58% confidence across 4 files suggests this is an established architectural practice rather than experimental code

## Consequences

Positive:
- Automatic validation of API requests and responses reduces manual validation code and eliminates inconsistent validation logic across endpoints
- Type annotations provide IDE support, static analysis capabilities, and self-documenting API contracts
- Framework integration (FastAPI response_model, Django model fields) ensures validation occurs at the boundary layer before data enters business logic
- Declarative field definitions create a single source of truth for domain entity schemas, reducing drift between API documentation and implementation

Negative:
- Tight coupling to validation framework (Pydantic, Django ORM) makes migration to alternative frameworks more difficult
- Complex validation rules may require custom validators or constraints, adding framework-specific knowledge requirements
- Model inheritance hierarchies can become complex when domain entities require multiple validation contexts (create vs update, public vs internal)
- Performance overhead of validation may impact high-throughput endpoints, requiring selective validation bypass in specific scenarios

## Alternatives

- Implement validation logic directly in endpoint handlers using manual type checking and conditional statements (rejected)
  Rejected because: Leads to code duplication, inconsistent validation rules across endpoints, and tight coupling between API layer and validation logic. Evidence shows no instances of manual validation in the detected pattern.
  When valid: Only appropriate for one-off endpoints with unique validation requirements that cannot be expressed declaratively
- Use JSON Schema validation with separate schema files for request/response validation (rejected)
  Rejected because: Separates validation rules from domain models, creating maintenance burden and potential drift between schemas and code. Evidence shows preference for code-first validation through BaseModel inheritance.
  When valid: Appropriate when API contracts must be shared with non-Python clients and schema-first design is required
- Define separate DTO classes for API layer and domain layer with explicit mapping logic (deferred)
  Rejected because: Not rejected; may be appropriate for complex domains where API contracts differ significantly from domain models
  When valid: When API versioning requires multiple representations of the same domain entity, or when domain models contain sensitive fields that should not be exposed

## Risks

- Framework-specific validation features (Pydantic validators, Django field options) create vendor lock-in and complicate framework migration
  Mitigation: Document validation requirements separately from implementation; use standard field types where possible; isolate framework-specific validation in dedicated modules
  Owner: Engineering team
- Validation errors may expose internal implementation details through error messages, creating security or information disclosure risks
  Mitigation: Implement error message sanitization layer; configure validation frameworks to return generic error messages for public APIs; log detailed errors internally
  Owner: Security team
- Complex nested models with deep validation hierarchies may introduce performance bottlenecks in high-throughput endpoints
  Mitigation: Profile validation performance in load testing; implement selective validation for trusted internal callers; consider validation caching for immutable models
  Owner: Performance engineering team

## Implementation Notes

- Use Pydantic BaseModel for FastAPI endpoints and Django models.Model for Django ORM-backed APIs; both provide declarative field validation
- Place field declarations at the top of model classes before methods, following the pattern observed in DJ012.py test fixtures
- Specify response_model parameter on FastAPI route decorators to enforce output validation, as demonstrated in FAST001.py fixtures
- For Django models, use Meta class to define model-level configuration (verbose_name, ordering) separate from field definitions
- When models require computed properties, use @property decorators with optional setters, as shown in PIE794.py User.buzz example

## Continuation Context


Verify commands:
- grep -r 'class.*BaseModel' --include='*.py' | grep -v test | wc -l
- grep -r '@app\.(get|post|put|delete).*response_model=' --include='*.py' | wc -l
- grep -r 'models\.Model' --include='*.py' | grep 'class.*models\.Model' | wc -l

Accept when:
- All public API endpoint handlers specify response_model parameter or equivalent validation mechanism
- All domain entity classes exposed through APIs inherit from BaseModel or equivalent validation base class
- Field declarations use typed annotations and framework-provided field types rather than untyped attributes
- Validation errors are caught and handled at API boundary before reaching business logic

## Enforcement

- Verified by: Static analysis tools (mypy, pyright) verify type annotations on model fields
- Verified by: Linting rules (flake8-django, flake8-pie) enforce model structure conventions
- Verified by: Code review checklist includes verification of BaseModel inheritance for API models
- Verified by: Integration tests validate that endpoints reject invalid input and return validated responses
- Violation handling: CI pipeline fails if API endpoints lack response_model or equivalent validation
- Violation handling: Linter warnings for model classes that define fields without type annotations
- Violation handling: Code review blocks merge if domain entities exposed through APIs do not inherit from validation base class
- Violation handling: Runtime validation errors are logged and monitored; repeated validation failures trigger investigation
- Exception process: Submit exception request to tech lead with justification for why structured validation is not appropriate
- Exception process: Document exception in ADR exceptions log with approval date and review timeline
- Exception process: Create follow-up ticket if exception is temporary (e.g., legacy migration)
- Exception process: Review all active exceptions quarterly to determine if they can be resolved