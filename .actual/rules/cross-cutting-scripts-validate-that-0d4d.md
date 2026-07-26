# Standardize .get() Dictionary Access for Integration Test Configuration: Scripts Validate That

These rules are ALWAYS ACTIVE for Python scripts in the `scripts/` directory that interact with external APIs, integration test modules that parse configuration from repositories, automation scripts that process TOML manifests, ecosystem check scripts that handle JSON data from external sources, and code generation scripts that parse AST definitions from external files.

### Rules

- **R-DICT-001** MUST: Scripts MUST use the `.get()` method when accessing dictionary keys from external data sources (GitHub API responses, crates.io API, TOML manifests, JSON configuration files) to prevent KeyError exceptions on missing optional fields.
- **R-DICT-002** MUST: Scripts MUST validate that retrieved values are not None before using them in operations that require non-null values.
- **R-DICT-003** SHOULD: When accessing nested optional structures, use chained `.get()` calls with empty dict defaults (e.g., `manifest.get('workspace', {}).get('package')`) to safely traverse the structure without raising KeyError.
- **R-DICT-004** SHOULD: Provide meaningful defaults to `.get()` when a sensible fallback exists (e.g., `config.get('timeout', 30)`) rather than relying on None returns.
- **R-DICT-005** SHOULD: Document which fields are required versus optional in module docstrings or comments near data access code.
- **R-DICT-006** MAY: Extract repeated `.get()` patterns into helper functions when accessing complex nested structures multiple times.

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