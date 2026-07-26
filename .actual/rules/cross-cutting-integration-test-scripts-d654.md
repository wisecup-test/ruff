# Standardize .get() Dictionary Access for Integration Test Configuration: Integration Test Scripts

These rules are ALWAYS ACTIVE for all Python scripts in the `scripts/` directory that interact with external APIs, integration test modules that parse configuration from repositories, automation scripts that process TOML manifests, ecosystem check scripts that handle JSON data from external sources, and code generation scripts that parse AST definitions from external files.

### Rules

- **R-INTTEST-001** MUST: Integration test scripts MUST use dictionary `.get()` method when accessing fields from external data sources (API responses, JSON configuration, TOML manifests).
- **R-INTTEST-002** MUST: When accessing external configuration, use the pattern: `value = config.get('key'); if value is not None: use_value(value)`.
- **R-INTTEST-003** SHOULD: For nested access with optional intermediate keys, use: `config.get('outer', {}).get('inner')` to safely traverse structure.
- **R-INTTEST-004** SHOULD: Provide meaningful defaults to `.get()` when a sensible fallback exists: `config.get('timeout', 30)` rather than `config.get('timeout')`.
- **R-INTTEST-005** SHOULD: Document which fields are required versus optional in module docstrings or comments near data access code.
- **R-INTTEST-006** MAY: Internal data structures with guaranteed schemas may use direct access with justification in code comments.
- **R-INTTEST-007** MAY: Performance-critical paths with validated schemas may use direct access after explicit validation, documented in module docstring.

### Verify

```bash
# Count .get() usage on external data structures
grep -r '\.get(' scripts/ python/ --include='*.py' | grep -E '(repository|manifest|data|package|config|item|node|job|run_data)\.' | wc -l

# Count direct bracket access on external configuration objects
grep -r '\["' scripts/ python/ --include='*.py' | grep -E '(repository|manifest|data|package|config)\[' | wc -l

# Run integration tests to validate graceful handling of missing fields
python -m pytest tests/ -k integration -v
```

**Accept when:**
- First verify command shows significant usage of `.get()` method on external data structures (>50 occurrences)
- Second verify command shows minimal direct bracket access on external configuration objects (<10 occurrences)
- Integration tests pass without KeyError exceptions from missing configuration fields

<enforcement>
Claude Code MUST NOT skip or defer verification. Code review checks for direct dictionary access on external data sources, integration test suite execution validates graceful handling of missing fields, and static analysis with grep patterns identifies non-compliant dictionary access.
</enforcement>