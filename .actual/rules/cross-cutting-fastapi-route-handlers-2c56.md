# Adopt FastAPI Path Parameter Validation with Pydantic Models: Fastapi Route Handlers

These rules are ALWAYS ACTIVE for all FastAPI route handlers accepting path parameters, dependency injection functions used for parameter validation, Pydantic BaseModel classes defining validation schemas, and async route handlers coordinating with validation dependencies.

### Rules

- **R-FASTAPI-001** MUST: All FastAPI route handlers MUST declare path parameters using the @app.get() decorator syntax with URL template placeholders in curly braces
- **R-FASTAPI-002** MUST: Path parameter validation MUST be implemented using Pydantic BaseModel classes with typed fields
- **R-FASTAPI-003** MUST: Dependency injection functions MUST be used for parameter validation via the Depends() mechanism
- **R-FASTAPI-004** SHOULD: Pydantic models SHOULD be defined in a dedicated validation module (e.g., api/validators.py) to promote reuse across endpoints
- **R-FASTAPI-005** SHOULD: Complex path parameter patterns (e.g., ISBN prefixes, multi-segment paths) SHOULD be documented with examples in endpoint docstrings
- **R-FASTAPI-006** SHOULD: Pydantic's Field() SHOULD be leveraged for additional validation constraints (min/max values, regex patterns, custom validators) beyond basic type checking
- **R-FASTAPI-007** MAY: Simple endpoints with no validation requirements beyond basic type conversion MAY be exempted with documented exception (EXC-001)

### Verify

```bash
# Verify FastAPI decorator syntax with path parameters
grep -r '@app\.get\|@app\.post\|@app\.put\|@app\.delete' --include='*.py' | grep -E '\{[a-zA-Z_][a-zA-Z0-9_]*\}'

# Count Pydantic BaseModel classes
grep -r 'class.*BaseModel' --include='*.py' | wc -l

# Count Depends() usage for dependency injection
grep -r 'Depends(' --include='*.py' | wc -l

# Run path parameter validation tests
python -m pytest tests/ -k 'test_path_param' -v
```

**Accept when:**
- All route handlers with path parameters use @app decorator syntax with curly-brace placeholders
- At least one Pydantic BaseModel class exists for validation and at least one Depends() usage is present
- Path parameter validation tests pass with 100% coverage for defined routes
- Invalid path parameters return appropriate 422 validation errors

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline MUST run grep-based pattern checks to verify decorator usage and Pydantic model presence. Code review MUST include verification of path parameter validation patterns. Automated tests MUST validate that invalid path parameters return appropriate 422 validation errors. CI build MUST fail if route handlers lack proper decorator syntax or validation models. Code review MUST block merge if validation patterns are not followed without documented exception.
</enforcement>