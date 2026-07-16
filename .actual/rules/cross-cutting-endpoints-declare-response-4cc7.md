# Enforce Domain Model Validation Through Declarative Field Definitions: Endpoints Declare Response

These rules are ALWAYS ACTIVE for all FastAPI endpoints, domain models, and dependency injection patterns that handle external inputs or define API contracts.

### Rules

- **R-VALIDATION-001** MUST: API endpoints MUST declare response_model parameters that reference domain models to enforce validation at service boundaries.

### Verify

```bash
# Count BaseModel subclasses in non-test code
grep -r 'class.*BaseModel' --include='*.py' | grep -v test | wc -l

# Check for duplicate field definitions (PIE794) and field ordering issues (DJ012)
ruff check --select PIE794,DJ012 .

# Count FastAPI endpoints with response_model declarations
grep -r 'response_model=' --include='*.py' | grep -E '@app\.(get|post|put|delete)' | wc -l

# Count Depends() usage with non-primitive types
grep -r 'Depends(' --include='*.py' | grep -v 'str.*Depends' | wc -l
```

**Accept when:**
- All domain models exposed to external inputs inherit from validation-capable base classes (BaseModel or models.Model)
- Linting checks for PIE794 (duplicate fields) and DJ012 (field ordering) pass in CI pipeline
- At least 90% of FastAPI endpoints with request/response bodies specify response_model parameters
- No instances of primitive-type parameters in Depends() calls where domain models would be appropriate

<enforcement>
Claude Code MUST NOT skip or defer verification. All new domain models and FastAPI endpoints must be checked against these rules before acceptance.
</enforcement>