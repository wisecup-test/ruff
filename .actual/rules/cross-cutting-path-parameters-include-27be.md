# Adopt FastAPI Path Parameter Validation with Pydantic Models: Path Parameters Include

These rules are ALWAYS ACTIVE for all FastAPI route handlers accepting path parameters, dependency injection functions used for parameter validation, Pydantic BaseModel classes defining validation schemas, and async route handlers coordinating with validation dependencies.

### Rules

- **R-FASTAPI-PATH-001** MAY: Path parameters MAY include type hints (e.g., `{thing_id:path}`) to specify parameter conversion behavior.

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
- All route handlers with path parameters use `@app` decorator syntax with curly-brace placeholders
- At least one Pydantic BaseModel class exists for validation and at least one `Depends()` usage is present
- Path parameter validation tests pass with 100% coverage for defined routes
- Invalid path parameters return appropriate 422 validation errors

<enforcement>
Claude Code MUST NOT skip or defer verification. All route handlers must follow the FastAPI path parameter validation pattern with Pydantic models and dependency injection. Violations must be caught during code review and CI pipeline checks.
</enforcement>