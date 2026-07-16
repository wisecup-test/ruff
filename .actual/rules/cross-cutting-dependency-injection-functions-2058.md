# Enforce Domain Model Validation Through Declarative Field Definitions: Dependency Injection Functions

These rules are ALWAYS ACTIVE for all domain models, API request/response contracts, Django ORM models, Pydantic BaseModel subclasses, and dependency injection parameter classes used with Depends().

### Rules

- **R-DI-001** SHOULD: Dependency injection functions used with Depends() SHOULD accept validated domain model instances rather than primitive types to ensure validation occurs before business logic execution.

### Verify

```bash
# Count BaseModel subclasses in non-test code
grep -r 'class.*BaseModel' --include='*.py' | grep -v test | wc -l

# Check for duplicate field definitions (PIE794) and field ordering issues (DJ012)
ruff check --select PIE794,DJ012 .

# Count FastAPI endpoints with response_model parameters
grep -r 'response_model=' --include='*.py' | grep -E '@app\.(get|post|put|delete)' | wc -l

# Count Depends() calls with non-primitive types
grep -r 'Depends(' --include='*.py' | grep -v 'str.*Depends' | wc -l
```

**Accept when:**
- All domain models exposed to external inputs inherit from validation-capable base classes (BaseModel or models.Model)
- Linting checks for PIE794 (duplicate fields) and DJ012 (field ordering) pass in CI pipeline
- At least 90% of FastAPI endpoints with request/response bodies specify response_model parameters
- No instances of primitive-type parameters in Depends() calls where domain models would be appropriate

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review and CI pipeline enforcement.
</enforcement>