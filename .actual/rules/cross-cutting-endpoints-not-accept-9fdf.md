# Enforce Domain Model Validation Through BaseModel Inheritance for Public API Contracts: Endpoints Not Accept

These rules are ALWAYS ACTIVE for all public API endpoints that accept or return structured data models, including FastAPI route handlers, Django model classes exposed through APIs, Pydantic BaseModel subclasses, and field declarations using framework-provided types.

### Rules

- **R-BASEMODEL-001** MUST_NOT: API endpoints MUST NOT accept or return unvalidated dictionaries or primitive types when structured domain entities are appropriate.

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

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis tools (mypy, pyright) must verify type annotations on model fields. Linting rules (flake8-django, flake8-pie) must enforce model structure conventions. Code review must verify BaseModel inheritance for API models. Integration tests must validate that endpoints reject invalid input and return validated responses. CI pipeline must fail if API endpoints lack response_model or equivalent validation.
</enforcement>