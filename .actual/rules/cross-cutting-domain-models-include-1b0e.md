# Enforce Domain Model Validation Through BaseModel Inheritance for Public API Contracts: Domain Models Include

These rules are ALWAYS ACTIVE for all public API endpoints that accept or return structured data models, including FastAPI route handlers, Django model classes exposed through APIs, Pydantic BaseModel subclasses, and field declarations using framework-provided types.

### Rules

- **R-DOMAIN-001** MUST: All public API endpoint handlers specify `response_model` parameter or equivalent validation mechanism to enforce output validation at the API boundary.
- **R-DOMAIN-002** MUST: All domain entity classes exposed through public APIs inherit from `BaseModel` (Pydantic) or equivalent validation base class (Django `models.Model`).
- **R-DOMAIN-003** MUST: Field declarations use typed annotations and framework-provided field types (CharField, StringField, BooleanField, etc.) rather than untyped attributes.
- **R-DOMAIN-004** MUST: Validation errors are caught and handled at the API boundary before reaching business logic.
- **R-DOMAIN-005** MAY: Domain models MAY include computed properties using `@property` decorators for derived values that do not require persistence.

### Verify

```bash
# Count BaseModel inheritance across codebase
grep -r 'class.*BaseModel' --include='*.py' | grep -v test | wc -l

# Count FastAPI endpoints with response_model parameter
grep -r '@app\.(get|post|put|delete).*response_model=' --include='*.py' | wc -l

# Count Django model classes
grep -r 'models\.Model' --include='*.py' | grep 'class.*models\.Model' | wc -l

# Verify type annotations on model fields
mypy --strict . 2>&1 | grep -c 'error:' || echo '0'

# Check for untyped field declarations
grep -r 'self\.[a-z_]* =' --include='*.py' | grep -v ': ' | wc -l
```

**Accept when:**
- All public API endpoint handlers specify `response_model` parameter or equivalent validation mechanism
- All domain entity classes exposed through APIs inherit from `BaseModel` or equivalent validation base class
- Field declarations use typed annotations and framework-provided field types rather than untyped attributes
- Validation errors are caught and handled at API boundary before reaching business logic
- Static analysis tools (mypy, pyright) verify type annotations on model fields with zero errors
- Linting rules (flake8-django, flake8-pie) enforce model structure conventions with no violations

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review approval. Violations must be resolved before merge, or an explicit exception must be granted by the tech lead with documented justification.
</enforcement>