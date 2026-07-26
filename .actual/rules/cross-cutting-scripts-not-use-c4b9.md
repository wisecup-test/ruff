# Standardize .get() Dictionary Access for Integration Test Configuration: Scripts Not Use

These rules are ALWAYS ACTIVE for Python scripts in the `scripts/` directory that interact with external APIs, integration test modules that parse configuration from repositories, automation scripts that process TOML manifests, ecosystem check scripts that handle JSON data from external sources, and code generation scripts that parse AST definitions from external files.

### Rules

- **R-DICT-001** MUST: Scripts MUST NOT use direct dictionary key access (dict[key]) for external configuration data that may be optional or missing.
- **R-DICT-002** SHOULD: Use .get() method with appropriate defaults when accessing external configuration: `value = config.get('key', default_value)`.
- **R-DICT-003** SHOULD: For nested access with optional intermediate keys, use chained .get() calls with empty dict defaults: `config.get('outer', {}).get('inner')`.
- **R-DICT-004** SHOULD: Add explicit None checks after .get() calls for fields used in subsequent operations.
- **R-DICT-005** SHOULD: Document which fields are required versus optional in module docstrings or comments near data access code.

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
- First verify command shows significant usage of .get() method on external data structures (>50 occurrences)
- Second verify command shows minimal direct bracket access on external configuration objects (<10 occurrences)
- Integration tests pass without KeyError exceptions from missing configuration fields

<enforcement>
Claude Code MUST NOT skip or defer verification. Code review checks for direct dictionary access on external data sources. Integration test suite execution validates graceful handling of missing fields. Static analysis with grep patterns identifies non-compliant dictionary access.
</enforcement>