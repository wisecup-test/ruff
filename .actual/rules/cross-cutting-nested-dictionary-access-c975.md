# Standardize .get() Dictionary Access for Integration Test Configuration: Nested Dictionary Access

These rules are ALWAYS ACTIVE for Python scripts in `scripts/` and integration test modules that interact with external APIs, configuration files, repositories, and ecosystem data sources.

### Rules

- **R-DICT-001** SHOULD: Nested dictionary access SHOULD chain .get() calls (e.g., `manifest.get('workspace', {}).get('package')`) to handle missing intermediate keys when accessing external configuration data.
- **R-DICT-002** SHOULD: Provide meaningful defaults to .get() when a sensible fallback exists (e.g., `config.get('timeout', 30)`) rather than `config.get('timeout')`.
- **R-DICT-003** SHOULD: Add explicit None checks after .get() calls for fields used in subsequent operations to prevent AttributeError or TypeError.
- **R-DICT-004** SHOULD: Document which fields are required versus optional in module docstrings or comments near data access code.
- **R-DICT-005** MAY: Extract repeated .get() patterns into helper functions when accessing complex nested structures multiple times.

### Verify

```bash
# Verify significant usage of .get() method on external data structures
grep -r '\.get(' scripts/ python/ --include='*.py' | grep -E '(repository|manifest|data|package|config|item|node|job|run_data)\.' | wc -l

# Verify minimal direct bracket access on external configuration objects
grep -r '\["' scripts/ python/ --include='*.py' | grep -E '(repository|manifest|data|package|config)\[' | wc -l

# Verify integration tests pass without KeyError exceptions
python -m pytest tests/ -k integration -v
```

**Accept when:**
- First verify command shows significant usage of .get() method on external data structures (>50 occurrences)
- Second verify command shows minimal direct bracket access on external configuration objects (<10 occurrences)
- Integration tests pass without KeyError exceptions from missing configuration fields

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands MUST pass before accepting code that accesses external configuration data.
</enforcement>