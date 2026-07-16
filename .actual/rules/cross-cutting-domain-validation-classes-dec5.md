# Adopt Pydantic BaseModel for Domain Validation in Web Framework Integrations: Domain Validation Classes

These rules are ALWAYS ACTIVE for all Python files in web framework integrations (FastAPI, Django) that define domain validation classes and API contracts.

### Rules

- **R-PYDANTIC-001** SHOULD: Domain validation classes SHOULD be named semantically to reflect their domain purpose (e.g., Item, PydanticParams) rather than technical implementation details.
- **R-PYDANTIC-002** MUST: All domain validation classes used in FastAPI response_model parameters MUST inherit from pydantic.BaseModel.
- **R-PYDANTIC-003** MUST: All BaseModel subclasses MUST define typed attributes using Python type annotations.
- **R-PYDANTIC-004** SHOULD: FastAPI routes SHOULD specify BaseModel classes in response_model parameter: `@app.post('/items/', response_model=Item)`.
- **R-PYDANTIC-005** SHOULD: For Django models requiring validation, SHOULD create separate BaseModel classes or use multiple inheritance carefully: `class ValidatedModel(BaseModel, models.Model)`.
- **R-PYDANTIC-006** SHOULD: When using dependency injection with Depends(), SHOULD ensure BaseModel classes are properly imported and resolvable in the dependency function signature.

### Verify

```bash
# Count BaseModel class definitions matching domain patterns
grep -r 'class.*BaseModel' --include='*.py' | grep -E '(Item|PydanticParams|.*Model)' | wc -l

# Count Pydantic BaseModel imports
grep -r 'from pydantic import BaseModel' --include='*.py' | wc -l

# Count FastAPI response_model usage
grep -r 'response_model=' --include='*.py' | grep -v '#' | wc -l
```

**Accept when:**
- All domain validation classes used in FastAPI response_model parameters inherit from pydantic.BaseModel
- All BaseModel subclasses define typed attributes using Python type annotations
- Grep commands return non-zero counts indicating presence of BaseModel usage pattern
- Domain validation classes use semantic naming reflecting business purpose rather than technical implementation
- FastAPI routes specify BaseModel classes in response_model parameters
- Type checking with mypy or pyright validates type annotations on BaseModel classes

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. Static analysis via Ruff linter rules (FAST001, FAST003, DJ012) checking BaseModel usage patterns is mandatory. Code review checklist verification of BaseModel inheritance for API contracts is required. CI pipeline type checking validation is required before merge.
</enforcement>