# Enforce Domain Model Validation Through BaseModel Inheritance for Public API Contracts: Fastapi Endpoints That

These rules are ALWAYS ACTIVE for all public API endpoints that accept or return structured data models, including FastAPI route handlers, Django model classes exposed through APIs, and Pydantic BaseModel subclasses used for request/response validation.

### Rules

- **R-DOMAIN-001** MUST: FastAPI endpoints that accept or return structured data MUST specify `response_model` parameter to enforce validation at the API boundary.
- **R-DOMAIN-002** MUST: All domain entity classes exposed through public APIs MUST inherit from `BaseModel` (Pydantic) or equivalent validation base class (Django `models.Model`).
- **R-DOMAIN-003** MUST: Field declarations in domain models MUST use typed annotations and framework-provided field types (CharField, StringField, BooleanField, etc.) rather than untyped attributes.
- **R-DOMAIN-004** SHOULD: Place field declarations at the top of model classes before methods, following established patterns in test fixtures.
- **R-DOMAIN-005** SHOULD: For Django models, use Meta class to define model-level configuration (verbose_name, ordering) separate from field definitions.
- **R-DOMAIN-006** SHOULD: When models require computed properties, use `@property` decorators with optional setters.
- **R-DOMAIN-007** MAY: Implement error message sanitization layer to prevent validation errors from exposing internal implementation details.

### Verify

```bash
# Count BaseModel subclasses in non-test files
grep -r 'class.*BaseModel' --include='*.py' | grep -v test | wc -l

# Count FastAPI endpoints with response_model parameter
grep -r '@app\.(get|post|put|delete).*response_model=' --include='*.py' | wc -l

# Count Django model classes
grep -r 'models\.Model' --include='*.py' | grep 'class.*models\.Model' | wc -l
```

**Accept when:**
- All public API endpoint handlers specify `response_model` parameter or equivalent validation mechanism
- All domain entity classes exposed through APIs inherit from `BaseModel` or equivalent validation base class
- Field declarations use typed annotations and framework-provided field types rather than untyped attributes
- Validation errors are caught and handled at API boundary before reaching business logic
- Type annotations are verified by static analysis tools (mypy, pyright)
- Model structure conventions are enforced by linting rules (flake8-django, flake8-pie)

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All public API endpoints and domain models must be inspected for BaseModel inheritance and response_model specification. Violations must be flagged during code review and CI pipeline checks must fail if validation mechanisms are absent.
</enforcement>