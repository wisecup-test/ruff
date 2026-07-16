# Standardize FastAPI Dependency Injection for Route Parameter Authentication: Authentication Authorization Parameters

These rules are ALWAYS ACTIVE for all FastAPI route handlers and endpoint definitions in this project.

### Rules

- **R-FAST-AUTH-001** MUST: Authentication and authorization parameters injected via `Depends()` or `Security()` MUST be declared in the route handler function signature.

### Verify

```bash
# Count routes without Depends or Security parameters
grep -r '@app\.(get|post|put|delete|patch)' --include='*.py' | xargs grep -L 'Depends\|Security' | wc -l

# Run ruff linting for FastAPI authentication checks
ruff check --select FAST002 .

# Extract and list all route handler functions
python -c "import ast; import sys; [print(f.name) for f in ast.parse(open(sys.argv[1]).read()).body if isinstance(f, ast.FunctionDef) and any(d.id in ['get','post','put','delete'] for d in getattr(f, 'decorator_list', []) if hasattr(d, 'id'))]" <file>
```

**Accept when:**
- All authenticated routes declare at least one `Depends()` or `Security()` parameter for authentication
- Linting checks (FAST002 or equivalent) pass with zero violations for missing authentication dependencies
- OpenAPI schema generation includes security requirements for all protected endpoints
- Public or intentionally unauthenticated routes are documented with a comment explaining why authentication is not required

<enforcement>
Claude Code MUST NOT skip or defer verification. All routes must be audited for authentication dependency declarations. CI pipeline MUST fail if linting detects routes missing required authentication dependencies. Pull requests MUST be blocked until authentication dependencies are added or explicit exemption is documented and approved by the security team lead.
</enforcement>