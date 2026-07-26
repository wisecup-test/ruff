# Standardize .get() Dictionary Access for Integration Test Configuration: Default Values Provided

These rules are ALWAYS ACTIVE for Python scripts in `scripts/` and integration test modules that interact with external APIs, configuration files, repositories, and ecosystem data sources.

### Rules

- **R-DICT-001** SHOULD: Default values SHOULD be provided to .get() calls when a sensible fallback exists for missing configuration.
- **R-DICT-002** MUST: Use the pattern `value = config.get('key'); if value is not None: use_value(value)` when accessing external configuration to prevent None propagation.
- **R-DICT-003** SHOULD: For nested access with optional intermediate keys, use `config.get('outer', {}).get('inner')` to safely traverse optional structures.
- **R-DICT-004** SHOULD: Provide meaningful defaults to .get() calls (e.g., `config.get('timeout', 30)`) rather than relying on implicit None defaults.
- **R-DICT-005** SHOULD: Document which fields are required versus optional in module docstrings or comments near data access code.
- **R-DICT-006** MAY: Extract repeated .get() patterns into helper functions when accessing complex nested structures multiple times.
- **R-DICT-007** MUST NOT: Use direct dictionary bracket access on external data sources without exception documentation; use .get() instead.
- **R-DICT-008** SHOULD: Add explicit None checks after .get() calls for fields used in subsequent operations to prevent AttributeError or TypeError.

### Verify

```bash
# Count .get() usage on external data structures
grep -r '\.get(' scripts/ python/ --include='*.py' | grep -E '(repository|manifest|data|package|config|item|node|job|run_data)\.' | wc -l

# Count direct bracket access on external configuration (should be minimal)
grep -r '\["' scripts/ python/ --include='*.py' | grep -E '(repository|manifest|data|package|config)\[' | wc -l

# Run integration tests to validate graceful handling of missing fields
python -m pytest tests/ -k integration -v
```

**Accept when:**
- First verify command shows significant usage of .get() method on external data structures (>50 occurrences)
- Second verify command shows minimal direct bracket access on external configuration objects (<10 occurrences)
- Integration tests pass without KeyError exceptions from missing configuration fields

<enforcement>
Claude Code MUST NOT skip or defer verification. Code review checks for direct dictionary access on external data sources are mandatory. Integration test suite execution validates graceful handling of missing fields. Static analysis with grep patterns identifies non-compliant dictionary access.
</enforcement>