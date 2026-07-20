# Airflow 3.2.x DAG Authoring Reference

## 1. Core Code Patterns

### DAG declaration (3 ways)
```python
# Context manager (preferred)
from airflow.sdk import DAG
with DAG(dag_id="my_dag", start_date=datetime(2021,1,1), schedule="@daily", catchup=False):
    EmptyOperator(task_id="task")

# Constructor + explicit dag= per operator
my_dag = DAG(dag_id="my_dag", start_date=..., schedule="@daily")
EmptyOperator(task_id="task", dag=my_dag)

# @dag decorator (function must be called at top level!)
from airflow.sdk import dag
@dag(start_date=..., schedule="@daily")
def generate_dag():
    EmptyOperator(task_id="task")
generate_dag()   # <-- required, else DAG is never registered
```
Import root is `airflow.sdk` (not `airflow.models`/`airflow` directly) — this is the Airflow 3 Task SDK surface: `DAG`, `dag`, `task`, `task_group`, `chain`, `cross_downstream`, `Label`, `Context`, `get_current_context`, `ObjectStoragePath`, `literal`, `PokeReturnValue`, `TriggerRule`.

### TaskFlow (`@task`) idiom
```python
from airflow.sdk import dag, task

@dag(schedule=None, start_date=pendulum.datetime(2021,1,1,tz="UTC"), catchup=False)
def etl():
    @task()
    def extract(): return {"a": 1}

    @task(multiple_outputs=True)   # splits returned dict into separate XComs
    def transform(data: dict) -> dict:
        return {"total": sum(data.values())}

    @task()
    def load(total: float): print(total)

    load(transform(extract())["total"])   # dependencies inferred automatically
etl()
```
- Return values become `XComArg`s; calling a task wires both data-passing *and* upstream/downstream edges — no manual `xcom_pull` needed.
- Mix TaskFlow and classic operators freely: pass `.output` of a TaskFlow task into an operator kwarg, or `task_instance.output`.
- Context access: add named kwargs (`ti`, `dag_run`, `next_ds`, etc.) to the function signature (preferred over `**kwargs` for perf), or call `get_current_context()` deep in a library function.
- `.override(task_id=..., retries=...)` lets you reuse/reparametrize a decorated task across DAGs.
- Variants: `@task.branch`, `@task.sensor`, `@task.virtualenv`, `@task.external_python`, `@task.docker`, `@task.kubernetes`, `@task.run_if(...)`/`@task.skip_if(...)`, `@task.bash()`.

### Operator instantiation
```python
with DAG("my-dag") as dag:
    ping = HttpOperator(endpoint="http://example.com/update/")
    email = EmailOperator(to="admin@example.com", subject="Update complete")
    ping >> email
```
`@task` (PythonOperator replacement) is recommended over classic `PythonOperator` when no Jinja templating of args is needed.

### Task dependency syntax
```python
first_task >> [second_task, third_task]
third_task << fourth_task
first_task.set_downstream([second_task, third_task])

from airflow.sdk import cross_downstream, chain
cross_downstream([op1, op2], [op3, op4])          # all-to-all
chain(op1, op2, op3, op4)                         # linear
chain(op1, [op2, op3], [op4, op5], op6)           # pairwise

from airflow.sdk import Label
my_task >> Label("When empty") >> other_task
```

### TaskGroups
```python
from airflow.sdk import task_group
@task_group()
def group1():
    task1 = EmptyOperator(task_id="task1")
group1() >> task3
```

### Branching
```python
@task.branch(task_id="branch_task")
def branch_func(ti=None):
    xcom_value = int(ti.xcom_pull(task_ids="start_task"))
    return "continue_task" if xcom_value >= 5 else None
```

## 2. Best Practices / Gotchas

- **Top-level registration**: Airflow only loads DAG objects present at *module top level* (in `globals()`). A `DAG()`/`@dag()` built inside a function and never assigned/called at top level is silently invisible.
- **DAG discovery heuristic**: files must contain the literal strings `airflow` and `dag` (case-insensitive) or they're skipped, unless `DAG_DISCOVERY_SAFE_MODE` is disabled or a custom `might_contain_dag_callable` is set.
- **Trigger rules + branching**: almost never use `all_success`/`all_failed` downstream of a branching operation — skips cascade through those rules and unintentionally skip join tasks. Use `none_failed_min_one_success` (or similar) for join nodes after branches.
- **f-string + Jinja collision**: both use `{}`. To emit a literal `{{ ds }}` from an f-string you need **four** braces: `f"echo {{{{ ds }}}}"`. Common beginner bug.
- **`params` name collision**: don't name a custom operator attribute `params` — collides with DAG serialization.
- **Template rendering is string-only by default**: XCom results passed via Jinja templating (`{{ ti.xcom_pull(...) }}`) render as **strings**, not native Python objects. Fix via a callable for the field, or `render_template_as_native_obj=True` on the DAG.
- **File-vs-literal ambiguity for templated fields**: strings ending in `template_ext` suffixes (e.g. `.sh`) are treated as file paths to load, not literal content — `bash_command="cat script.sh"` errors with `TemplateNotFound`. Use `airflow.sdk.literal(...)` to force literal treatment, or clear `template_ext`.
- **Dynamic DAGs**: fine to use loops/functions to build tasks, but keep DAG **topology** stable across runs; use dynamism mainly for config values, not changing task graph shape run-to-run.
- **Packaged/zipped DAGs**: no compiled libs (`.so`), no pickling-based serialization, and zip contents land on `sys.path` — avoid name clashes with other installed packages.
- **`.airflowignore`**: default syntax is `glob` in Airflow 3 (was `regexp` pre-3).
- **Object serialization for TaskFlow custom args**: only built-ins, `@dataclass`/`@attr.define`-decorated classes, or classes implementing `serialize()`/`deserialize()` (+ `__version__: ClassVar[int]`) can cross task boundaries as arguments/returns.
- **Testing**: `dag.test()` (optionally `use_executor=True`) at bottom of DAG file for a quick local run; `airflow tasks test <dag> <task> <date>` for single task instances (no DB state written).
- **Timezones**: always use timezone-aware `pendulum` dates for `start_date`; avoid stdlib `datetime.timezone`.
- **`retries`/`owner`**: every task needs `task_id` (inherits `owner` default `airflow`); argument precedence is explicit kwarg > `default_args` > operator default.

## 3. Airflow 3-specific changes vs Airflow 2 habits

- **Import path change**: DAG/task/task_group/etc. now come from `airflow.sdk`, not `airflow` / `airflow.operators.python` / `airflow.models`. `BaseOperator`, `Context`, `chain`, `cross_downstream`, `Label`, `TriggerRule`, `get_current_context`, `ObjectStoragePath` are all under `airflow.sdk`.
- **SLAs removed**: the Airflow 2 SLA feature was removed in 3.0, replaced in 3.1 by **Deadline Alerts** (`DeadlineAlert`, `DeadlineReference`, configurable callback e.g. `SmtpNotifier`), attached via the DAG's `deadline=` argument. See `best-practices.md`.
- **`.airflowignore` default syntax** changed from `regexp` to `glob` in Airflow 3.
- **Human-in-the-Loop (HITL) operators** are new in 3.1: `HITLEntryOperator`, `HITLOperator`, `ApprovalOperator`, `HITLBranchOperator` — pause a DAG run for human input/approval/branch choice, with `notifiers`, `on_success_callback`, `on_failure_callback`, `assigned_users` for access control; results read back via normal XCom (`ti.xcom_pull`).
- **Object Storage API** (`ObjectStoragePath`) provides a `pathlib`-like, provider-agnostic abstraction (`s3://conn_id@bucket/path`) instead of provider-specific hooks/SDKs for file I/O. See `data-passing-sensors.md`.
- New trigger rules beyond the Airflow-2 set: `all_done_min_one_success`, `none_failed_min_one_success`, `one_done`.
- **Backfill** has a first-class CLI/UI flow (`airflow backfill create --dag-id ... --reprocessing-behavior ... --run-backwards`) distinct from simple catchup.
