# Use @task Decorator for Airflow Task Definition with Context Access: Tasks That Return

These rules are ALWAYS ACTIVE for all Python functions decorated with @task from airflow.decorators, task functions accessing Airflow runtime context, and task functions retrieving configuration through Variable.get().

### Rules

- **R-TASK-001** MUST: Tasks that return structured data MUST use type annotations (dict, Dict[str, int], Mapping[str, int], or collections.abc.Mapping) to declare output contracts.

### Verify

```bash
# Verify @task decorator usage across fixture files
grep -r '@task' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l

# Verify context parameter declarations in task functions
grep -r 'def.*\*\*context' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l

# Verify Variable.get() usage for configuration retrieval
grep -r 'Variable\.get' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l

# Verify ruff linter test suite includes AIR202, AIR301, AIR003, AIR304 checks
python -m pytest -k 'AIR202 or AIR301 or AIR003' --collect-only | grep 'test session starts'
```

**Accept when:**
- All task functions use @task decorator from airflow.decorators (grep finds consistent @task usage across fixture files)
- Tasks accessing runtime context declare **context parameter or call get_current_context() (grep finds context access patterns)
- Configuration retrieval uses Variable.get() with appropriate parameters (grep finds Variable.get calls with default or deserialize_json parameters)
- Ruff linter test suite includes AIR202, AIR301, AIR003, AIR304 checks covering task decorator patterns (pytest collection shows test cases for these rules)

<enforcement>
Claude Code MUST NOT skip or defer verification. Pre-commit hooks running ruff_linter with AIR202, AIR301, AIR003, AIR304 rules enabled are mandatory. CI pipeline static analysis stage MUST fail builds on linter violations. Code review checklist MUST require @task decorator usage and type annotations for task return values.
</enforcement>