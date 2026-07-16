# Enforce Domain Model Validation Through Declarative Field Definitions: Domain Models Define

These rules are ALWAYS ACTIVE for all domain models representing business entities with validation requirements, including API request and response models in FastAPI endpoints, Django ORM models with user-supplied data fields, Pydantic BaseModel subclasses used for data transfer objects, and dependency injection parameter classes used with Depends().

### Rules

- **R-DMV-001** MUST: Domain models MUST define validation constraints through declarative field definitions using typed field classes (StringField, CharField, BooleanField) or type annotations with validation metadata.
- **R-DMV-002** MUST: All domain models exposed to external inputs MUST inherit from validation-capable base classes (BaseModel or models.Model).
- **R-DMV-003** MUST: Place all field definitions at the top of the class body before Meta classes, methods, and properties to maintain consistent structure.
- **R-DMV-004** MUST: Avoid duplicate field definitions within the same model class; if field behavior needs to be extended, use property decorators with custom getters/setters instead.
- **R-DMV-005** MUST: FastAPI endpoints with request/response bodies MUST specify response_model parameters with the appropriate domain model class to enforce validation on responses.
- **R-DMV-006** MUST: Dependency injection parameters used with Depends() MUST use dedicated parameter classes inheriting from BaseModel rather than primitive types to ensure validation occurs before handler execution.
- **R-DMV-007** SHOULD: Use Pydantic BaseModel for API contracts and data transfer objects; use Django models.Model for ORM entities with database persistence.

### Verify

```bash
# Count BaseModel subclasses in non-test code
grep -r 'class.*BaseModel' --include='*.py' | grep -v test | wc -l

# Check for duplicate field definitions (PIE794) and field ordering issues (DJ012)
ruff check --select PIE794,DJ012 .

# Count FastAPI endpoints with response_model parameters
grep -r 'response_model=' --include='*.py' | grep -E '@app\.(get|post|put|delete)' | wc -l

# Count Depends() calls with domain models
grep -r 'Depends(' --include='*.py' | grep -v 'str.*Depends' | wc -l
```

**Accept when:**
- All domain models exposed to external inputs inherit from validation-capable base classes (BaseModel or models.Model)
- Linting checks for PIE794 (duplicate fields) and DJ012 (field ordering) pass in CI pipeline
- At least 90% of FastAPI endpoints with request/response bodies specify response_model parameters
- No instances of primitive-type parameters in Depends() calls where domain models would be appropriate
- No unsafe model instantiation patterns (construct() bypass) detected in security-critical paths

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for domain models in scope. Violations must be escalated to the architecture team or documented as exceptions with EXC-001 reference and remediation timeline.
</enforcement>