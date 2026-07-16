# Adopt FastAPI Path Parameter Validation with Pydantic Models: Path Parameter Names

These rules are ALWAYS ACTIVE for all FastAPI route handlers accepting path parameters, dependency injection functions used for parameter validation, Pydantic BaseModel classes defining validation schemas, and async route handlers coordinating with validation dependencies.

### Rules

- **R-PATHPARAM-001** SHOULD: Path parameter names in URL templates SHOULD match the corresponding function parameter names for clarity.

### Verify

```bash
# Verify FastAPI decorator syntax with path parameter templates
grep -r '@app\.get\|@app\.post\|@app\.put\|@app\.delete' --include='*.py' | grep -E '\{[a-zA-Z_][a-zA-Z0-9_]*\}'

# Count Pydantic BaseModel classes for validation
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
Claude Code MUST NOT skip or defer verification. CI pipeline runs grep-based pattern checks to verify decorator usage and Pydantic model presence. Code review checklist includes verification of path parameter validation patterns. Automated tests validate that invalid path parameters return appropriate 422 validation errors. CI build fails if route handlers lack proper decorator syntax or validation models. Code review blocks merge if validation patterns are not followed without documented exception.
</enforcement>