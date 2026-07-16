# Adopt Pydantic BaseModel for Domain Validation in Web Framework Integrations: Domain Validation Classes

These rules are ALWAYS ACTIVE for all files matching the configured scope.

### Rules

- **R-PYDANTIC-001** MUST: Domain validation classes MUST inherit from pydantic.BaseModel when used in FastAPI response_model parameters or Django model extensions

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

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis via Ruff linter rules (FAST001, FAST003, DJ012) checking BaseModel usage patterns is mandatory. Code review checklist must verify BaseModel inheritance for API contracts. CI pipeline type checking with mypy or pyright must validate type annotations on BaseModel classes. Linter failures block PR merge until BaseModel patterns are corrected.
</enforcement>