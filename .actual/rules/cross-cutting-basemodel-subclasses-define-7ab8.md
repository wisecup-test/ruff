# Adopt Pydantic BaseModel for Domain Validation in Web Framework Integrations: Basemodel Subclasses Define

These rules are ALWAYS ACTIVE for all Python files in web framework integrations (FastAPI, Django) that define domain validation classes and API contracts.

### Rules

- **R-BASEMODEL-001** MUST: BaseModel subclasses MUST define typed attributes using Python type annotations (e.g., `name: str`, `my_id: int`).

### Verify

```bash
# Count BaseModel subclasses in codebase
grep -r 'class.*BaseModel' --include='*.py' | grep -E '(Item|PydanticParams|.*Model)' | wc -l

# Count Pydantic imports
grep -r 'from pydantic import BaseModel' --include='*.py' | wc -l

# Count FastAPI response_model usage
grep -r 'response_model=' --include='*.py' | grep -v '#' | wc -l
```

**Accept when:**
- All domain validation classes used in FastAPI `response_model` parameters inherit from `pydantic.BaseModel`
- All BaseModel subclasses define typed attributes using Python type annotations
- Grep commands return non-zero counts indicating presence of BaseModel usage pattern
- Type checking with mypy or pyright validates type annotations on all BaseModel classes

<enforcement>
Clause Code MUST NOT skip or defer verification. Linter failures (FAST001, FAST003, DJ012) block PR merge until BaseModel patterns are corrected.
</enforcement>