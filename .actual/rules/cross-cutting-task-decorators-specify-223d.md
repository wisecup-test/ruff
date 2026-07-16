# Use @task Decorator for Airflow Task Definition with Context Access: Task Decorators Specify

These rules are ALWAYS ACTIVE for all Python functions decorated with @task from airflow.decorators, task functions accessing Airflow runtime context, and task functions retrieving configuration through Variable.get().

### Rules

- **R-TASK-001** SHOULD: Task decorators SHOULD specify operational parameters (trigger_rule, retries, start_date) as decorator arguments rather than in task body logic.
- **R-TASK-002** SHOULD: Access runtime context via **context parameter in task function signature; use context.get('key', default_value) for optional context parameters to handle missing keys gracefully.
- **R-TASK-003** SHOULD: Annotate task return types with dict, Dict[str, int], Mapping[str, int], or collections.abc.Mapping when returning structured data to establish explicit output contracts.
- **R-TASK-004** SHOULD: Replace deprecated context keys: use logical_date instead of execution_date; calculate date offsets programmatically using pendulum/datetime instead of relying on next_ds, prev_ds, tomorrow_ds, yesterday_ds.
- **R-TASK-005** SHOULD: Retrieve configuration through Variable.get() with explicit default parameter or deserialize_json=True for JSON-serialized values; document required variables in DAG-level comments.

### Verify

```bash
# Count @task decorator usage
grep -r '@task' --include='*.py' . | wc -l

# Verify context parameter declarations
grep -r 'def.*\*\*context' --include='*.py' . | wc -l

# Verify Variable.get() usage
grep -r 'Variable\.get' --include='*.py' . | wc -l

# Run ruff linter checks for Airflow task patterns
python -m ruff check --select AIR202,AIR301,AIR003,AIR304 .
```

**Accept when:**
- All task functions use @task decorator from airflow.decorators (grep finds consistent @task usage across Python files)
- Tasks accessing runtime context declare **context parameter or call get_current_context() (grep finds context access patterns)
- Configuration retrieval uses Variable.get() with appropriate parameters (grep finds Variable.get calls with default or deserialize_json parameters)
- Ruff linter checks AIR202, AIR301, AIR003, AIR304 pass without violations for task decorator patterns
- Task return types are annotated with dict, Dict, Mapping, or collections.abc.Mapping for structured outputs
- Deprecated context keys (execution_date, tomorrow_ds, yesterday_ds) are not used; logical_date is used instead

<enforcement>
Claude Code MUST NOT skip or defer verification. Pre-commit hooks running ruff_linter with AIR202, AIR301, AIR003, AIR304 rules enabled are mandatory. CI pipeline static analysis stage MUST fail builds on linter violations. Code review MUST enforce @task decorator usage and type annotations for task return values.
</enforcement>