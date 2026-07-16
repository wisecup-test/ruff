# Adopt FastAPI Path Parameter Validation with Pydantic Models: Route Handlers Declared

These rules are ALWAYS ACTIVE for all FastAPI route handlers accepting path parameters, dependency injection functions used for parameter validation, and Pydantic BaseModel classes defining validation schemas.

### Rules

- **R-FASTAPI-001** SHOULD: Route handlers SHOULD be declared as async functions when performing I/O operations or coordinating with async dependencies.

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
Claude Code MUST NOT skip or defer verification of these rules. CI pipeline must run grep-based pattern checks to verify decorator usage and Pydantic model presence. Code review must verify path parameter validation patterns before merge. Automated tests must validate that invalid path parameters return appropriate 422 validation errors.
</enforcement>