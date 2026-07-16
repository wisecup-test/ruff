# Enforce Domain Model Validation Through Declarative Field Definitions: Domain Models Use

These rules are ALWAYS ACTIVE for all domain models representing business entities with validation requirements, API request and response models in FastAPI endpoints, Django ORM models with user-supplied data fields, Pydantic BaseModel subclasses used for data transfer objects, and dependency injection parameter classes used with Depends().

### Rules

- **R-DMV-001** MUST: All domain models exposed to external inputs inherit from validation-capable base classes (BaseModel or models.Model).
- **R-DMV-002** MUST: Place all field definitions at the top of the class body before Meta classes, methods, and properties to maintain consistent structure.
- **R-DMV-003** MUST: Avoid duplicate field definitions within the same model class; if field behavior needs to be extended, use property decorators with custom getters/setters instead.
- **R-DMV-004** MUST: FastAPI endpoints with request/response bodies MUST specify response_model parameters with the appropriate domain model class to enforce validation on responses.
- **R-DMV-005** MUST: For dependency injection with Depends(), create dedicated parameter classes inheriting from BaseModel rather than using primitive types to ensure validation occurs before handler execution.
- **R-DMV-006** MAY: Domain models MAY use property decorators with custom setters for complex validation logic that cannot be expressed through declarative field definitions alone.

### Verify

```bash
# Count BaseModel subclasses in non-test code
grep -r 'class.*BaseModel' --include='*.py' | grep -v test | wc -l

# Check for duplicate fields (PIE794) and field ordering issues (DJ012)
ruff check --select PIE794,DJ012 .

# Verify FastAPI endpoints specify response_model
grep -r 'response_model=' --include='*.py' | grep -E '@app\.(get|post|put|delete)' | wc -l

# Check for Depends() usage with domain models
grep -r 'Depends(' --include='*.py' | grep -v 'str.*Depends' | wc -l
```

**Accept when:**
- All domain models exposed to external inputs inherit from validation-capable base classes (BaseModel or models.Model)
- Linting checks for PIE794 (duplicate fields) and DJ012 (field ordering) pass in CI pipeline
- At least 90% of FastAPI endpoints with request/response bodies specify response_model parameters
- No instances of primitive-type parameters in Depends() calls where domain models would be appropriate

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules R-DMV-001 through R-DMV-006 must be checked during code review and CI pipeline execution. Violations of MUST rules block merge to main branch. MAY rules are advisory but should be considered for complex validation scenarios.
</enforcement>