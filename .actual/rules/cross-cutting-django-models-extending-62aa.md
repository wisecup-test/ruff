# Adopt Pydantic BaseModel for Domain Validation in Web Framework Integrations: Django Models Extending

These rules are ALWAYS ACTIVE for all Python files in the codebase that integrate web frameworks (FastAPI, Django) with validation libraries (Pydantic) for request/response handling and model definition.

### Rules

- **R-PYDANTIC-001** SHOULD: Django models extending BaseModel SHOULD maintain separation between validation logic (BaseModel) and persistence logic (models.Model).

### Verify

```bash
# Verify BaseModel usage patterns across domain classes
grep -r 'class.*BaseModel' --include='*.py' | grep -E '(Item|PydanticParams|.*Model)' | wc -l

# Verify BaseModel imports from pydantic
grep -r 'from pydantic import BaseModel' --include='*.py' | wc -l

# Verify response_model usage in FastAPI routes
grep -r 'response_model=' --include='*.py' | grep -v '#' | wc -l
```

**Accept when:**
- All domain validation classes used in FastAPI response_model parameters inherit from pydantic.BaseModel
- All BaseModel subclasses define typed attributes using Python type annotations
- Grep commands return non-zero counts indicating presence of BaseModel usage pattern
- Django models that require validation use separate BaseModel classes or carefully managed multiple inheritance
- Validation logic is clearly separated from persistence logic in ORM model definitions

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis via Ruff linter rules (FAST001, FAST003, DJ012) checking BaseModel usage patterns is mandatory. Code review checklist verification of BaseModel inheritance for API contracts is required. CI pipeline type checking with mypy or pyright validating type annotations on BaseModel classes must pass before merge.
</enforcement>