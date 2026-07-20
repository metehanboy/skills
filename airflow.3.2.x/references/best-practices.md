# Airflow 3.2.x Best-Practices Checklist (DAGs, Operators, Plugins)

This is the canonical checklist. When writing or reviewing Airflow DAG code, check every applicable rule here.

## 1. Core Best-Practice Rules

**Task design / idempotency**
- Never produce partial output from a task — treat tasks like DB transactions (atomicity). Retries must not leave half-written data.
- Use UPSERT, not INSERT, on retry. INSERT causes duplicate rows on re-run.
- Read/write from a specific partition (e.g. keyed by `data_interval_start`), never "latest available" data. Upstream data can change between retries, breaking reproducibility.
- Never use `datetime.now()` for business logic inside a task. Produces a different result on every re-run; fine only for logging. (Also triggers "DAG version inflation" — see testing-debugging.md.)
- Put shared values (`conn_id`, S3 paths) in `default_args`, not per-task. Reduces typos, single source of truth.

**Communication between tasks**
- Don't store files/config on local disk between tasks. Tasks may run on different workers (Celery/K8s executor) with no shared filesystem.
- Use XCom for small data; use remote storage (S3/HDFS) + XCom-the-path for large data.
- Never store credentials in task code. Use Connections/Secrets Backend instead — keeps secrets out of source and DB in plaintext (see security.md).

**Top-level code (the most important rule)**
- No DB access, network calls, or heavy computation at DAG top level (outside `execute`/`@task` bodies). The scheduler re-parses every DAG file every `min_file_process_interval` seconds — expensive top-level code multiplies against every parse cycle and can stall the whole scheduler.
- Move expensive imports (pandas, torch, tensorflow, etc.) inside the callable, not at module top. Import statements run at parse time too.
- Avoid `Variable.get()` at top level; use Jinja `{{ var.value.<name> }}` / `{{ var.json.<name> }}` instead, or enable the Variable cache with a TTL.
- Don't resolve Variables/Connections in a custom Timetable's `__init__` args or at its module top level — defer to inside methods.
- To check if code is "top-level," add `print()` and run `python your_dag.py`; anything printed executes at parse time.

**Operators/Hooks**
- Never do expensive work (I/O, DB, network) in an operator's `__init__`. Operators are instantiated once per scheduler parse cycle; slow constructors slow down the whole scheduler.
- Only instantiate Hooks inside `execute()` (or a method called from it), never in `__init__`. `execute()` runs only during an actual DAG run; the constructor runs on every parse.
- Keep in-memory/transient state (e.g. a job id for `on_kill`) in the Operator, not the Hook. Keeps hooks stateless and reusable.

**Testing & environments**
- DAG Loader Test: run `python your_dag.py` (or `time python ...`) to catch import errors and measure/optimize parse time; run in an environment identical to the scheduler's (deps, env vars).
- Write unit tests: DAG loads without `import_errors`, DAG structure (task deps) matches expectations, and custom operators produce the right `TaskInstanceState`/XCom via `dag.test()`.
- Add self-checks (sensors) after data-producing tasks to validate output before downstream tasks depend on it.
- Maintain a staging environment before deploying to prod; parameterize behavior (paths, DB targets) via env vars — never hardcode values that require manual edits per environment.
- Mock Variables/Connections in tests via `AIRFLOW_VAR_{KEY}` / `AIRFLOW_CONN_{CONN_ID}` env vars + `mock.patch.dict("os.environ", ...)` instead of hitting the real metadata DB.

**DAG complexity/performance**
- Prefer linear DAG structure (`A >> B >> C`) over deeply nested/exponential dependency trees. Fewer scheduling candidates at any point = less scheduler overhead.
- Don't cram too many DAGs in one file if it slows down UI reflection of changes — one file = one FileProcessor.
- Don't copy-paste near-identical DAG code across many files; use dynamic DAG generation instead (see scheduling.md §10).
- Use `ruff check dags/ --select AIR3` to catch deprecated patterns and enforce Airflow-specific best practices (AIR rules).

**Task deletion & watcher pattern**
- Avoid deleting tasks from an existing DAG; logs/history become inaccessible in Grid/Graph view — prefer a new DAG.
- Use the **watcher pattern** for DAGs using `TriggerRule.ALL_DONE` teardown tasks: add a task with `trigger_rule=TriggerRule.ONE_FAILED` downstream of *all* other tasks so the DAG Run correctly reports failure even when a teardown always succeeds.

**Upgrades/maintenance**
- Back up the metadata DB before migrations; pause DAGs (`dags pause`/`dags unpause`) rather than disabling the whole scheduler.
- Keep "integration test" DAGs exercising real external services with dev/test credentials to validate an upgrade before flipping on all production DAGs.
- Prune old data with `airflow db clean` before large migrations.

## 2. Custom Operators & TaskFlow Decorators

**Custom Operator skeleton**
```python
from airflow.sdk import BaseOperator

class HelloOperator(BaseOperator):
    template_fields: Sequence[str] = ("name",)   # jinja-rendered attrs
    ui_color = "#ff0000"
    ui_fgcolor = "#000000"
    custom_operator_name = "Howdy"

    def __init__(self, name: str, **kwargs) -> None:
        super().__init__(**kwargs)
        self.name = name          # assign raw param, no transforms here

    def execute(self, context):
        message = f"Hello {self.name}"
        return message             # becomes XCom
```
- `template_fields` names **must match** constructor param names exactly; assign only via direct assignment — no transformation (e.g. `.lower()`) at assignment time; do it in `execute()`.
- Subclass to extend `template_fields`: `template_fields = (*Base.template_fields, "world")`.
- Use `template_ext = (".sql",)` to render file contents; `template_fields_renderers = {"field": "json"}` (or dot-path `"configuration.query.sql": "sql"`) to control UI syntax highlighting.
- Put external-service logic in a **Hook**, not the operator, for reuse across operators; keep only in-memory execution state in the operator itself.
- Sensors: extend `BaseSensorOperator`, implement `poke()`; use `reschedule` mode for long polls to free the worker slot, but decorate with `@poke_mode_only()` if the sensor keeps internal state (reschedule mode can't preserve state between pokes).

**Custom TaskFlow `@task.foo` decorator** (for provider authors)
1. Create `FooDecoratedOperator(FooOperator, airflow.decorators.base.DecoratedOperator)`; set `custom_operator_name = "@task.foo"`.
2. Wrap it in a factory function using `task_decorator_factory`:
```python
from airflow.sdk.bases.decorator import task_decorator_factory

def foo_task(python_callable=None, multiple_outputs=None, **kwargs):
    return task_decorator_factory(
        python_callable=python_callable,
        multiple_outputs=multiple_outputs,
        decorated_operator_class=FooDecoratedOperator,
        **kwargs,
    )
```
3. Register in `get_provider_info()`: `"task-decorators": [{"name": "foo", "class-name": "pkg.module.foo_task"}]`. `name` must be a valid Python identifier.
4. Optionally add a `.pyi` stub (keyword-only args + `@overload` for bare-decorator use) for IDE autocomplete.

## 3. Deadline Alerts / Notifications / Callbacks / Tags / Owner Links

**Deadline Alerts** (replaces SLA — SLA checked only *after* DAG finishes; Deadlines fire as soon as the threshold passes, independent of DAG completion):
```python
from airflow.sdk import AsyncCallback, DAG, DeadlineAlert, DeadlineReference
from airflow.providers.slack.notifications.slack_webhook import SlackWebhookNotifier

with DAG(
    dag_id="deadline_alert_example",
    deadline=DeadlineAlert(
        reference=DeadlineReference.DAGRUN_QUEUED_AT,   # also: DAGRUN_LOGICAL_DATE, FIXED_DATETIME(dt), AVERAGE_RUNTIME(max_runs=, min_runs=)
        interval=timedelta(minutes=15),                 # negative interval = fire before the reference
        callback=AsyncCallback(SlackWebhookNotifier, kwargs={"text": "missed deadline"}),
    ),
):
    ...
```
- `AsyncCallback` runs in the **Triggerer** (must be top-level, importable, e.g. in `plugins/`; restart Triggerer on change). `SyncCallback` runs on the **executor** (importable on worker; supports `executor="..."` kwarg).
- Custom callbacks accept `**kwargs`; Airflow injects `context` automatically if the callable accepts it — do not put a `context` key in `kwargs` (raises `ValueError` at parse time).
- `deadline=` accepts a **list** of `DeadlineAlert` for tiered/escalating alerts.
- Custom reference: subclass `BaseDeadlineReference`, decorate with `@deadline_reference()`, implement `_evaluate_with(self, *, session, **kwargs)` returning a **timezone-aware** datetime; restart API server after adding.

**Notifiers** — subclass `BaseNotifier`, override `notify(self, context)` (and optionally `async_notify`); set `template_fields` for Jinja-rendered attrs. Used as DAG/task `on_*_callback`s.

**DAG tags**: `DAG(dag_id=..., tags=["team-a"])` — filters DAGs in UI, filter persisted in a cookie; stale tags cleaned via `airflow db clean`.

**Owner links**: `DAG(..., owner_links={"airflow": "https://airflow.apache.org"})`, then set `owner="airflow"` on tasks — turns the owner into a clickable link (http or `mailto:`) instead of a search filter.

**Plugins** (custom views/links/listeners):
- Extra links: subclass `BaseOperatorLink`, implement `get_link(operator, *, ti_key)`, register via `operator_extra_links` on the operator or an `AirflowPlugin`.
- Listener plugin: write hookimpl functions (`on_task_instance_running`, `on_dag_run_failed`, etc.) in a module, register via `AirflowPlugin.listeners = [module]`; place in `plugins/`.
- UI customization: `fastapi_apps`, `fastapi_root_middlewares`, `external_views`, `react_apps` on `AirflowPlugin`; dashboard alerts via `DASHBOARD_UIALERTS` in `airflow_local_settings.py` (static list or dynamic `list` subclass with `__iter__`).
