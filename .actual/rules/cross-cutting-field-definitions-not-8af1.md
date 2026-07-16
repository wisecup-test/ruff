# Enforce Domain Model Validation Through Declarative Field Definitions: Field Definitions Not

These rules are ALWAYS ACTIVE for all domain models representing business entities with validation requirements, API request and response models in FastAPI endpoints, Django ORM models with user-supplied data fields, Pydantic BaseModel subclasses used for data transfer objects, and dependency injection parameter classes used with Depends().

### Rules

- **R-DOMAIN-001** MUST_NOT: Field definitions MUST_NOT be duplicated within the same model class, as duplicate field declarations create ambiguous validation behavior.
- **R-DOMAIN-002** MUST: All domain models exposed to external inputs inherit from validation-capable base classes (BaseModel or models.Model).
- **R-DOMAIN-003** MUST: Place all field definitions at the top of the class body before Meta classes, methods, and properties to maintain consistent structure.
- **R-DOMAIN-004** SHOULD: When defining FastAPI endpoints, always specify response_model parameter with the appropriate domain model class to enforce validation on responses.
- **R-DOMAIN-005** SHOULD: For dependency injection with Depends(), create dedicated parameter classes inheriting from BaseModel rather than using primitive types to ensure validation occurs before handler execution.
- **R-DOMAIN-006** SHOULD: Use Pydantic BaseModel for API contracts and data transfer objects; use Django models.Model for ORM entities with database persistence.

### Verify

```bash
# Count BaseModel subclasses in non-test code
grep -r 'class.*BaseModel' --include='*.py' | grep -v test | wc -l

# Check for duplicate field definitions (PIE794) and field ordering issues (DJ012)
ruff check --select PIE794,DJ012 .

# Count FastAPI endpoints with response_model specified
grep -r 'response_model=' --include='*.py' | grep -E '@app\.(get|post|put|delete)' | wc -l

# Count Depends() usage with domain models
grep -r 'Depends(' --include='*.py' | grep -v 'str.*Depends' | wc -l
```

**Accept when:**
- All domain models exposed to external inputs inherit from validation-capable base classes (BaseModel or models.Model)
- Linting checks for PIE794 (duplicate fields) and DJ012 (field ordering) pass in CI pipeline
- At least 90% of FastAPI endpoints with request/response bodies specify response_model parameters
- No instances of primitive-type parameters in Depends() calls where domain models would be appropriate
- No duplicate field definitions detected within any model class
- All field definitions appear at the top of class bodies before Meta classes and methods

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. Violations of R-DOMAIN-001 through R-DOMAIN-003 (MUST level) are blocking. Violations of R-DOMAIN-004 through R-DOMAIN-006 (SHOULD level) require documented justification. CI pipeline MUST fail on linting violations (PIE794, DJ012) preventing merge to main branch.
</enforcement>