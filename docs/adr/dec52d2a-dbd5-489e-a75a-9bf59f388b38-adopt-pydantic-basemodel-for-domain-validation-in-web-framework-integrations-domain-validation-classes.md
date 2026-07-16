# Adopt Pydantic BaseModel for Domain Validation in Web Framework Integrations: Domain Validation Classes

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase integrates web frameworks (FastAPI, Django) with validation libraries (Pydantic) for request/response handling and model definition
- Test fixtures demonstrate validation patterns across 3 files with BaseModel inheritance used for domain entities (Item, PydanticParams) and Django model extensions (StrBeforeFieldInheritedModel)
- FastAPI integration shows BaseModel classes serving as response_model parameters and dependency injection targets, establishing a contract between API boundaries and validation logic
- Django integration shows BaseModel patterns extending ORM models, indicating validation layer separation from persistence concerns
- The pattern appears in linter test fixtures (ruff_linter/resources/test/fixtures), suggesting these validation patterns are being enforced or checked for compliance

## Problem Statement

Web framework integrations require consistent validation of incoming requests, outgoing responses, and domain entities across HTTP boundaries and ORM layers. Without a standardized validation approach, teams may implement ad-hoc validation logic that is difficult to test, maintain, and enforce across API contracts and data models.

## Decision

1. SHOULD: Domain validation classes SHOULD be named semantically to reflect their domain purpose (e.g., Item, PydanticParams) rather than technical implementation

## Policy Block

- SHOULD Domain validation classes SHOULD be named semantically to reflect their domain purpose (e.g., Item, PydanticParams) rather than technical implementation

## Rationale

- Evidence shows consistent use of pydantic.BaseModel across 3 test fixture files with 92.33% confidence, indicating an established pattern in the codebase
- FastAPI integration (FAST001.py, FAST003.py) demonstrates BaseModel serving as the contract layer between HTTP boundaries and application logic, enabling automatic request/response validation
- Django integration (DJ012.py) shows BaseModel extending ORM models, separating validation concerns from persistence and enabling reuse of validation logic across layers
- The pattern appears in linter test fixtures, suggesting organizational intent to enforce this validation approach through static analysis tooling

## Consequences

Positive:
- Automatic validation of request/response data at API boundaries reduces boilerplate validation code and runtime errors
- Type-safe domain models with IDE autocomplete support improve developer experience and reduce type-related bugs
- Separation of validation logic from persistence logic enables independent testing and reuse of validation rules
- Standardized validation approach across FastAPI and Django integrations reduces cognitive load and improves code consistency

Negative:
- Introduces dependency on Pydantic library, increasing bundle size and creating coupling to external validation framework
- BaseModel inheritance adds runtime overhead for validation execution on every request/response cycle
- Mixing Django ORM models with Pydantic BaseModel may create confusion about which validation layer is authoritative
- Complex validation scenarios may require learning Pydantic-specific features (validators, root_validators) beyond standard Python

## Alternatives

- Use dataclasses with manual validation functions instead of Pydantic BaseModel (rejected)
  Rejected because: Dataclasses lack automatic validation, serialization, and framework integration that BaseModel provides for FastAPI/Django use cases
  When valid: Valid for internal domain models that do not cross API boundaries or require automatic validation
- Use Django Forms/ModelForms for all validation including FastAPI endpoints (rejected)
  Rejected because: Django Forms are tightly coupled to Django's request/response cycle and lack native FastAPI integration for async validation
  When valid: Valid for Django-only applications without FastAPI integration requirements
- Implement custom validation decorators and type checking without external libraries (rejected)
  Rejected because: Custom validation requires significant maintenance effort and lacks the ecosystem, tooling, and community support of established libraries
  When valid: Valid for projects with strict zero-dependency requirements or highly specialized validation needs

## Risks

- Pydantic version upgrades may introduce breaking changes to validation behavior or BaseModel API
  Mitigation: Pin Pydantic version in dependency management, establish comprehensive validation test suite, monitor Pydantic changelog for breaking changes
  Owner: engineering team
- Performance degradation in high-throughput endpoints due to validation overhead on every request
  Mitigation: Profile validation performance in production-like load tests, implement caching for repeated validations, consider validation bypass for trusted internal services
  Owner: engineering team
- Confusion between Django model validation and Pydantic validation may lead to inconsistent validation enforcement
  Mitigation: Document clear separation of concerns: Pydantic for API contracts, Django for persistence constraints; establish team guidelines on which layer handles specific validation types
  Owner: engineering team

## Implementation Notes

- Import BaseModel from pydantic and define domain classes with typed attributes: `from pydantic import BaseModel; class Item(BaseModel): name: str`
- In FastAPI routes, specify BaseModel classes in response_model parameter: `@app.post('/items/', response_model=Item)`
- For Django models requiring validation, create separate BaseModel classes or use multiple inheritance carefully: `class ValidatedModel(BaseModel, models.Model)`
- When using dependency injection with Depends(), ensure BaseModel classes are properly imported and resolvable in the dependency function signature

## Continuation Context


Verify commands:
- grep -r 'class.*BaseModel' --include='*.py' | grep -E '(Item|PydanticParams|.*Model)' | wc -l
- grep -r 'from pydantic import BaseModel' --include='*.py' | wc -l
- grep -r 'response_model=' --include='*.py' | grep -v '#' | wc -l

Accept when:
- All domain validation classes used in FastAPI response_model parameters inherit from pydantic.BaseModel
- All BaseModel subclasses define typed attributes using Python type annotations
- Grep commands return non-zero counts indicating presence of BaseModel usage pattern

## Enforcement

- Verified by: Static analysis via Ruff linter rules (FAST001, FAST003, DJ012) checking BaseModel usage patterns
- Verified by: Code review checklist verifying BaseModel inheritance for API contracts
- Verified by: CI pipeline type checking with mypy or pyright validating type annotations on BaseModel classes
- Violation handling: Linter failures block PR merge until BaseModel patterns are corrected
- Violation handling: Code review feedback requests refactoring of ad-hoc validation to BaseModel approach
- Violation handling: Runtime validation errors in non-compliant endpoints logged and tracked for remediation
- Exception process: Document exception rationale in ADR amendment or inline code comments
- Exception process: Obtain approval from tech lead for validation patterns that cannot use BaseModel
- Exception process: Add linter ignore comments with ticket reference for tracked technical debt