# Standardize .get() Dictionary Access for Integration Test Configuration: Scripts Use Direct

These rules are ALWAYS ACTIVE for all Python scripts in the `scripts/` directory and integration test modules that interact with external APIs, configuration files, repositories, and ecosystem data sources.

### Rules

- **R-DICT-001** MAY: Scripts MAY use direct key access for internal data structures created and controlled within the same module.
- **R-DICT-002** MUST: Scripts MUST use `.get()` method when accessing configuration data from external sources (repositories, manifests, API responses, JSON files, TOML files).
- **R-DICT-003** SHOULD: Scripts SHOULD provide meaningful defaults to `.get()` when a sensible fallback exists (e.g., `config.get('timeout', 30)` rather than `config.get('timeout')`).
- **R-DICT-004** SHOULD: Scripts SHOULD use the pattern `value = config.get('key'); if value is not None: use_value(value)` when accessing external configuration to validate retrieved values.
- **R-DICT-005** SHOULD: Scripts SHOULD use chained `.get()` calls with empty dict defaults for safe navigation of nested optional structures (e.g., `manifest.get('workspace', {}).get('package')`).
- **R-DICT-006** SHOULD: Scripts SHOULD document which fields are required versus optional in module docstrings or comments near data access code.
- **R-DICT-007** MUST: Scripts MUST NOT use direct bracket access on external configuration objects without explicit KeyError exception handling.
- **R-DICT-008** SHOULD: Scripts SHOULD validate intermediate value types when schema allows non-dict values before chaining `.get()` calls.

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
Claude Code MUST NOT skip or defer verification. Code review checks for direct dictionary access on external data sources are mandatory. Integration test suite execution validates graceful handling of missing fields. Static analysis with grep patterns identifies non-compliant dictionary access.
</enforcement>