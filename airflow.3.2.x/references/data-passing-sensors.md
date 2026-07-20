# Airflow 3.2.x Data-Passing & Sensors Reference

## XComs

```python
# push / pull via task instance
ti.xcom_push(key="identifier", value=any_serializable_value)
ti.xcom_pull(key="identifier", task_ids="task-1")

# return_value auto-push (operators & @task default do_xcom_push=True)
value = ti.xcom_pull(task_ids="pushing_task")  # key defaults to "return_value"
# constant: BaseXCom.XCOM_RETURN_KEY

# multiple outputs
@task(do_xcom_push=True, multiple_outputs=True)
def push_multiple():
    return {"key1": "value1", "key2": "value2"}

key1 = ti.xcom_pull(task_ids="push_multiple", key="key1")

# Jinja template access
"SELECT * FROM {{ task_instance.xcom_pull(task_ids='foo', key='table_name') }}"
```

- Access XCom only via `get_current_context()` / task instance methods — no direct DB model access.
- **Small data only** — never pass dataframes/large blobs via XCom.
- **On retry, XComs from the failed attempt are cleared** — cannot use XCom to persist state across retries or across sensor pokes.
- **Object Storage XCom Backend**: for large/high-volume data, use the common-io provider's object-storage backend instead of the DB-backed `BaseXCom`.
- **Custom backend**: set `xcom_backend` config; subclass `BaseXCom`, override `serialize_value`/`deserialize_value` (and optionally `purge`, called by `delete`).

## Variables

```python
from airflow.sdk import Variable
foo = Variable.get("foo")
bar = Variable.get("bar", deserialize_json=True)
baz = Variable.get("baz", default=None)

# via context (preferred inside tasks)
context = get_current_context()
my_variable = context["var"]["value"].get("my_variable_name")  # raw string
# context["var"]["json"] for structured data

# Jinja
"{{ var.value.<name> }}"
"{{ var.json.<name> }}"
```

- Variables are **global** config (or team-scoped under Multi-Team) — for task-to-task data, use XComs instead.
- Treat every top-level `Variable.get()` call as a per-DAG-parse DB query and avoid it outside task bodies — use Jinja templating instead (see `best-practices.md`).

## Params

```python
from airflow.sdk import DAG, task, Param, get_current_context

with DAG("the_dag", params={"x": Param(5, type="integer", minimum=3), "my_int_param": 6}) as dag:
    @task.python
    def example_task():
        ctx = get_current_context()
        ctx["dag"].params["my_int_param"]   # default value only
        ctx["params"]["my_int_param"]        # manually-provided (trigger-time) value
    example_task()

if __name__ == "__main__":
    dag.test(run_conf={"my_int_param": 42})
```

- **Dag-level params via `dag.params` only ever show defaults** — to get user-supplied trigger values inside a TaskFlow Dag body, use `params`/`ti` context, not the `dag` object.
- **Task-level params**: `PythonOperator(params={...})`, accessible as `params.my_int_param` (attr) or `context["params"]["my_int_param"]`. Precedence: user-supplied (trigger) > task-level > Dag-level.
- Templated access: `"{{ params.my_int_param + 10 }}"` — returns string by default; set `render_template_as_native_obj=True` on the DAG to preserve native types.
- **JSON Schema validation**: `Param(default, type=..., minimum=, maximum=, enum=, format=, minLength=, maxLength=...)` — full JSON Schema draft 2020-12 spec supported.
  - If `schedule` is set, params with defaults are validated **at parse time**; if `schedule=None`, validation happens **at trigger time** (lets you force required params with no valid default).
  - Custom `Param` subclasses are **not supported** (security restriction).
- Trigger UI Form is auto-generated from Dag-level params (scalars auto-boxed; `Param` attrs like `title`, `description`/`description_md`, `section`, `const` control rendering).
- `core.dag_run_conf_overrides_params=False` disables runtime param overrides, turning defaults into constants.

## Sensors

```python
BashSensor(
    task_id="wait_for_file",
    bash_command="test -f /data/input.csv",
    poke_interval=60,
    timeout=60 * 60,
    mode="reschedule",
)
```

- Two modes: **`poke`** (default) — holds a worker slot for the entire wait; **`reschedule`** — releases the slot between checks, task is deferred and rescheduled after `poke_interval`.
  - Rule of thumb: sub-minute checks → `poke`; longer intervals → `reschedule`.
- `timeout` is measured from first execution attempt (not per-poke); on timeout, task **fails** unless `soft_fail=True` → marked **SKIPPED**.
- `exponential_backoff` + `max_wait` grow the interval between checks for flaky external systems.
- Prefer purpose-built provider sensors (e.g. `FileSensor`, which supports deferrable mode) over generic `BashSensor` for efficiency.
- `@task.sensor` decorator for lightweight custom sensors:
```python
from airflow.sdk import PokeReturnValue, task

@task.sensor(poke_interval=60, timeout=3600, mode="reschedule")
def wait_for_upstream() -> PokeReturnValue:
    return PokeReturnValue(is_done=True, xcom_value="xcom_value")
```
- Sensor **poke state cannot rely on XCom** to persist between pokes (XComs are cleared per attempt).

## ObjectStoragePath

```python
from airflow.sdk import ObjectStoragePath

base = ObjectStoragePath("s3://aws_default@my-bucket/")        # conn id in username
base = ObjectStoragePath("s3://my-bucket/", conn_id="aws_default")  # equivalent

subdir = base / "subdir"

@task
def read_file(path: ObjectStoragePath) -> str:
    with path.open() as f:
        return f.read()

# Pass paths between tasks via XCom (ObjectStoragePath is serializable)
@task
def create(path: ObjectStoragePath) -> ObjectStoragePath:
    return path / "new_file.txt"
```

- Requires provider install for scheme (e.g. `apache-airflow-providers-amazon[s3fs]` for s3); `file` scheme built in.
- Object stores are **not real filesystems**: no atomic rename (copy+delete, risk of loss on failed copy), emulated/slow directory listing, seeking may be costly/unsupported.
- Custom backend registration (`attach(protocol=..., fs=...)`) must happen at **top-level of the Dag file** to be visible across tasks/workers.
- Exposes `.fs` (fsspec filesystem) for integration with DuckDB, Iceberg, etc.

## Backfill / Debug (brief)

- `airflow backfill create --dag-id ... --start-date --end-date --reprocessing-behavior {none|failed|completed} --max-active-runs N --run-backwards --dag-run-conf '{...}'`; backfill `max_active_runs` independent of Dag-level setting; dry-run mode available; only meaningful for time-scheduled Dags.
- Debugging: `if __name__ == "__main__": dag.test()` in a DAG file for single-process, fail-fast local runs (works with SQLite); `dag.test(mark_success_pattern="regex")` auto-skips matching tasks (e.g., sensors); `dag.test(use_executor=True)` runs via configured executor. See `testing-debugging.md` for the full workflow.

## Message Queues (brief)

- Enables event-driven Dag triggering: the Triggerer polls external queues via `BaseTrigger` subclasses (async, non-blocking) instead of classic time/dependency scheduling — conceptually the async sibling of sensors for reactive pipelines.

## Multi-Team (brief, experimental — preview until 3.3)

- Adds team-scoped **Variables/Connections/Pools**; team resolution chain: Task → Dag → Dag Bundle → Team.
- Env var patterns: `AIRFLOW_VAR__{TEAM}___{KEY}`, `AIRFLOW_CONN__{TEAM}___{CONN_ID}`.
- Team-aware `Variable.get`/Connection lookup falls back to global if no team-specific value exists.
- **Dag IDs, Variable keys, and Connection IDs remain globally unique** across teams (like S3 bucket names) — recommend team-prefixed naming conventions.
- Not fully isolated: shared metadata DB/scheduler; logical, not tenant-level, isolation.
