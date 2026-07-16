# Adopt Pydantic BaseModel for Domain Validation in Web Framework Integrations: Basemodel Classes Used

These rules are ALWAYS ACTIVE for all Python files in web framework integrations (FastAPI, Django) and domain validation layers.

### Rules

- **R-BASEMODEL-001** MUST: All domain validation classes used in FastAPI `response_model` parameters inherit from `pydantic.BaseModel`.
- **R-BASEMODEL-002** MUST: All BaseModel subclasses define typed attributes using Python type annotations.
- **R-BASEMODEL-003** MAY: BaseModel classes MAY be used with generic type parameters (list[Item], Dict[str, Item]) in response_model declarations.
- **R-BASEMODEL-004** SHOULD: Django models requiring validation should create separate BaseModel classes or use multiple inheritance carefully to separate validation concerns from persistence.

### Verify

```bash
# Count BaseModel class definitions matching domain entity patterns
grep -r 'class.*BaseModel' --include='*.py' | grep -E '(Item|PydanticParams|.*Model)' | wc -l

# Count BaseModel imports from pydantic
grep -r 'from pydantic import BaseModel' --include='*.py' | wc -l

# Count response_model usage in FastAPI routes
grep -r 'response_model=' --include='*.py' | grep -v '#' | wc -l
```

**Accept when:**
- All domain validation classes used in FastAPI response_model parameters inherit from pydantic.BaseModel
- All BaseModel subclasses define typed attributes using Python type annotations
- Grep commands return non-zero counts indicating presence of BaseModel usage pattern
- Type checking with mypy or pyright validates type annotations on BaseModel classes

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis via Ruff linter rules (FAST001, FAST003, DJ012) checking BaseModel usage patterns is mandatory. Linter failures block PR merge until BaseModel patterns are corrected.
</enforcement>