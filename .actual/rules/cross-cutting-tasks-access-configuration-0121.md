# Use @task Decorator for Airflow Task Definition with Context Access: Tasks Access Configuration

These rules are ALWAYS ACTIVE for all Python functions decorated with @task from airflow.decorators, task functions accessing Airflow runtime context, and task functions retrieving configuration through Variable.get().

### Rules

- **R-TASK-001** SHOULD: Tasks SHOULD access configuration through Variable.get() rather than direct environment variable access to maintain Airflow's configuration abstraction.
- **R-TASK-002** MUST: All new task definitions MUST use @task decorator from airflow.decorators with operational parameters (trigger_rule, retries, start_date) specified as decorator arguments.
- **R-TASK-003** MUST: Tasks accessing runtime context MUST declare **context parameter in task function signature or call get_current_context().
- **R-TASK-004** SHOULD: Task functions SHOULD use context.get('key', default_value) for optional context parameters to handle missing keys gracefully.
- **R-TASK-005** MUST: Task return types MUST be annotated with dict, Dict[str, int], Mapping[str, int], or collections.abc.Mapping when returning structured data to establish explicit output contracts.
- **R-TASK-006** MUST: Configuration retrieval through Variable.get() MUST include explicit default parameter or deserialize_json=True for JSON-serialized values.
- **R-TASK-007** MUST: Deprecated context keys MUST NOT be used; use logical_date instead of execution_date; calculate date offsets programmatically using pendulum/datetime instead of next_ds, prev_ds, tomorrow_ds, yesterday_ds.

### Verify

```bash
# Verify @task decorator usage across fixture files
grep -r '@task' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l

# Verify context parameter declarations
grep -r 'def.*\*\*context' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l

# Verify Variable.get() usage
grep -r 'Variable\.get' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l

# Verify ruff linter test suite includes required checks
python -m pytest -k 'AIR202 or AIR301 or AIR003' --collect-only | grep 'test session starts'

# Run ruff linter checks for violations
ruff check --select AIR202,AIR301,AIR003,AIR304 --include='*.py' .
```

**Accept when:**
- All task functions use @task decorator from airflow.decorators (grep finds consistent @task usage across fixture files)
- Tasks accessing runtime context declare **context parameter or call get_current_context() (grep finds context access patterns)
- Configuration retrieval uses Variable.get() with appropriate parameters (grep finds Variable.get calls with default or deserialize_json parameters)
- Ruff linter test suite includes AIR202, AIR301, AIR003, AIR304 checks covering task decorator patterns (pytest collection shows test cases for these rules)
- No violations detected by ruff linter checks AIR202, AIR301, AIR003, AIR304 in the codebase

<enforcement>
Claude Code MUST NOT skip or defer verification. Pre-commit hooks running ruff_linter with AIR202, AIR301, AIR003, AIR304 rules enabled are mandatory. CI pipeline static analysis stage MUST fail builds on linter violations. Code review MUST enforce @task decorator usage and type annotations for task return values.
</enforcement>