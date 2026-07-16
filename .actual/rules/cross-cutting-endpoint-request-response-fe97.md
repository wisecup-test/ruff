# Enforce Domain Model Validation Through BaseModel Inheritance for Public API Contracts: Endpoint Request Response

These rules are ALWAYS ACTIVE for all public API endpoints that accept or return structured data models, including FastAPI route handlers, Django model classes exposed through APIs, and Pydantic BaseModel subclasses used for request/response validation.

### Rules

- **R-API-001** MUST: API endpoint request and response models MUST declare fields with explicit type annotations and validation constraints using framework-provided field types (CharField, StringField, BooleanField, Pydantic field types, etc.).

### Verify

```bash
# Count BaseModel subclasses in non-test code
grep -r 'class.*BaseModel' --include='*.py' | grep -v test | wc -l

# Count FastAPI endpoints with response_model parameter
grep -r '@app\.(get|post|put|delete).*response_model=' --include='*.py' | wc -l

# Count Django model classes
grep -r 'models\.Model' --include='*.py' | grep 'class.*models\.Model' | wc -l
```

**Accept when:**
- All public API endpoint handlers specify response_model parameter or equivalent validation mechanism
- All domain entity classes exposed through APIs inherit from BaseModel or equivalent validation base class
- Field declarations use typed annotations and framework-provided field types rather than untyped attributes
- Validation errors are caught and handled at API boundary before reaching business logic

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis tools (mypy, pyright) verify type annotations on model fields. Linting rules (flake8-django, flake8-pie) enforce model structure conventions. Code review checklist includes verification of BaseModel inheritance for API models. Integration tests validate that endpoints reject invalid input and return validated responses. CI pipeline fails if API endpoints lack response_model or equivalent validation.
</enforcement>