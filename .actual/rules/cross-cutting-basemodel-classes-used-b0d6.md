# Adopt Pydantic BaseModel for Domain Validation in Web Framework Integrations: Basemodel Classes Used

These rules are ALWAYS ACTIVE for all Python files in web framework integrations (FastAPI, Django) that define domain entities, API contracts, or validation models.

### Rules

- **R-BASEMODEL-001** MUST: BaseModel classes used in dependency injection (Depends()) MUST be resolvable and properly imported.

### Verify

```bash
# Count BaseModel class definitions matching domain entity patterns
grep -r 'class.*BaseModel' --include='*.py' | grep -E '(Item|PydanticParams|.*Model)' | wc -l

# Count pydantic BaseModel imports
grep -r 'from pydantic import BaseModel' --include='*.py' | wc -l

# Count FastAPI response_model usage
grep -r 'response_model=' --include='*.py' | grep -v '#' | wc -l
```

**Accept when:**
- All domain validation classes used in FastAPI response_model parameters inherit from pydantic.BaseModel
- All BaseModel subclasses define typed attributes using Python type annotations
- Grep commands return non-zero counts indicating presence of BaseModel usage pattern
- BaseModel classes used in Depends() are properly imported and resolvable in dependency function signatures

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis via Ruff linter rules (FAST001, FAST003, DJ012) and mypy/pyright type checking MUST validate BaseModel patterns before code review approval.
</enforcement>