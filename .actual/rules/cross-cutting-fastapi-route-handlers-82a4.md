# Adopt Pydantic BaseModel for Domain Validation in Web Framework Integrations: Fastapi Route Handlers

These rules are ALWAYS ACTIVE for all FastAPI route handlers and domain validation classes that cross HTTP boundaries or integrate with web framework request/response cycles.

### Rules

- **R-FAST-001** SHOULD: FastAPI route handlers SHOULD use BaseModel classes as response_model parameters to enforce response validation.

### Verify

```bash
# Check for BaseModel usage in domain classes
grep -r 'class.*BaseModel' --include='*.py' | grep -E '(Item|PydanticParams|.*Model)' | wc -l

# Check for pydantic BaseModel imports
grep -r 'from pydantic import BaseModel' --include='*.py' | wc -l

# Check for response_model usage in FastAPI routes
grep -r 'response_model=' --include='*.py' | grep -v '#' | wc -l
```

**Accept when:**
- All domain validation classes used in FastAPI response_model parameters inherit from pydantic.BaseModel
- All BaseModel subclasses define typed attributes using Python type annotations
- Grep commands return non-zero counts indicating presence of BaseModel usage pattern
- FastAPI routes specify BaseModel classes in response_model parameter: `@app.post('/items/', response_model=Item)`
- BaseModel classes are properly imported from pydantic and resolvable in dependency injection contexts

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis via linter rules (FAST001, FAST003, DJ012) checking BaseModel usage patterns is mandatory. Code review checklist must verify BaseModel inheritance for API contracts. CI pipeline type checking with mypy or pyright must validate type annotations on BaseModel classes.
</enforcement>