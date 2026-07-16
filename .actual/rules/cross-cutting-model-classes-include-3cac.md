# Enforce Domain Model Validation Through BaseModel Inheritance for Public API Contracts: Model Classes Include

These rules are ALWAYS ACTIVE for all public API endpoints that accept or return structured data models, including FastAPI route handlers, Django model classes exposed through APIs, and Pydantic BaseModel subclasses used for request/response validation.

### Rules

- **R-BASEMODEL-001** SHOULD: Model classes SHOULD include metadata declarations (e.g., Meta class in Django models) to define model-level configuration separate from field definitions.

### Verify

```bash
# Count BaseModel inheritance across codebase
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
- Django models include Meta class for model-level configuration separate from field definitions
- Pydantic models include field-level type annotations and validation constraints

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis tools (mypy, pyright) must verify type annotations. Linting rules (flake8-django, flake8-pie) must enforce model structure conventions. Code review must verify BaseModel inheritance for all API models. Integration tests must validate endpoint rejection of invalid input and return of validated responses.
</enforcement>