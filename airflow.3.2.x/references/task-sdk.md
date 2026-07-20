# Airflow 3 Task SDK Reference

## 1. What It Is & Why

The **Task SDK** (`apache-airflow-task-sdk`, importable as `airflow.sdk`) decouples DAG authoring/task execution from Airflow core (scheduler, API server, metadata DB). In Airflow 3, tasks no longer access the metadata DB directly — a **Task Execution API** handles all runtime interaction (state transitions, heartbeats, XComs, Variables, Connections) via a Supervisor process that spawns an isolated Task Runner subprocess per task. This gives a stable, forward-compatible authoring surface across Airflow versions and enables running tasks in remote/non-Python runtimes (containers, edge, compiled binaries).

**Rule: for any Airflow 3.x DAG code, import from `airflow.sdk`, not `airflow.models` or `airflow.operators`.**

```python
# Old (Airflow 2 / internal)          # New (Airflow 3 Task SDK)
from airflow.models import DAG        from airflow.sdk import DAG
from airflow.models import BaseOperator   from airflow.sdk import BaseOperator
from airflow.decorators import dag, task  from airflow.sdk import dag, task
```

Key `airflow.sdk` surface: `DAG`, `dag()`, `task`, `task_group()`, `setup()`, `teardown()`, `asset()`, `BaseOperator`, `BaseAsyncOperator`, `BaseBranchOperator`, `BaseSensorOperator`, `BaseHook`, `BaseNotifier`, `BaseOperatorLink`, `BaseXCom`, `ResumableJobMixin`, `Connection`, `Variable`, `TaskGroup`, `TaskInstance`, `XComArg`, `Param`, `ParamsDict`, `TriggerRule`, `TaskInstanceState`, `DagRunState`, `WeightRule`, `RetryPolicy`/`ExceptionRetryPolicy`/`RetryRule`/`RetryAction`, `Asset`/`AssetAlias`/`AssetOrTimeSchedule`, `CronTriggerTimetable`, `chain()`, `chain_linear()`, `cross_downstream()`, `Label`, `get_current_context()`, `get_parsing_context()`, `literal()`, `Context`, `conf`, `macros`, `log.mask_secret()`. Provider operators (e.g. `airflow.providers.standard.operators.bash.BashOperator`, `airflow.providers.http.operators.http.HttpOperator`) still import from `airflow.providers.*` — only core authoring primitives moved to `airflow.sdk`.

Old-style context access (`def task(**context)`) is superseded by `get_current_context()`.

## 2. Core Code Patterns

**Minimal DAG:**
```python
from airflow.sdk import dag, task

@dag(tags=["example"])
def example_simplest_dag():
    @task
    def my_task():
        pass
    my_task()
```

**Custom operator + TaskFlow mix:**
```python
from airflow.sdk import BaseOperator, dag, task

class GetRequestOperator(BaseOperator):
    template_fields = ("url",)
    def __init__(self, *, url: str, **kwargs):
        super().__init__(**kwargs)
        self.url = url
    def execute(self, context):
        return httpx.get(self.url).json()

@dag(schedule=None, catchup=False, tags=["example"])
def example_dag_decorator(url: str = "https://httpbingo.org/get"):
    get_ip = GetRequestOperator(task_id="get_ip", url=url)
    @task(multiple_outputs=True)
    def prepare_command(raw_json: dict): ...
    command_info = prepare_command(get_ip.output)
```

**TaskFlow (extract/transform/load) tutorial pattern:**
```python
@dag(schedule=None, catchup=False, tags=["example"])
def tutorial_taskflow_api():
    @task()
    def extract(): ...
    @task(multiple_outputs=True)
    def transform(order_data_dict: dict): ...
    @task()
    def load(total_order_value: float): ...

    order_data = extract()
    order_summary = transform(order_data)
    load(order_summary["total_order_value"])

tutorial_taskflow_api()
```

**Setup/teardown & task groups:** use `@task_group`, `@setup`/`@teardown`, `task.as_teardown(setups=...)`, or `with outer_teardown(outer_setup()):` context-manager style to scope setup/teardown across nested groups. See scheduling.md §9.

**Assets:** `Asset("s3://...")`, schedule DAGs on assets (`schedule=[asset]`, `schedule=(a & b)`, `schedule=(a | b)`), `AssetAlias` for indirection, `AssetOrTimeSchedule` + `CronTriggerTimetable` for combined asset/time schedules. See scheduling.md §5.

## 3. Dynamic Task Mapping (SDK view)

Use `.expand()` (kwargs only) to fan out task instances at runtime; `.partial()` fixes static kwargs combined with mapped ones.

```python
from airflow.sdk import DAG, task

@task
def add_one(x: int): return x + 1
@task
def sum_it(values: list[int]): print(sum(values))

with DAG(dag_id="dynamic-map-simple", start_date=...) as dag:
    summed = sum_it(values=add_one.expand(x=[1, 2, 3, 4, 5]))

# static + mapped
add.partial(y=10).expand(x=[1, 2, 3])
```

Mapped inputs arrive as lazy proxies; wrap in `list()` to force evaluation. `@task_group` can itself be `.expand()`-ed. Only keyword args allowed in `expand()`. Full details/warnings in scheduling.md §7.

## 4. Deferred vs Async Operators (added 3.2)

- **Deferred operators** (`deferrable=True`, e.g. `HttpOperator`) release the worker slot while waiting on a Triggerer; best for single/few external events.
- **Async Python operators** use `async def` task functions + async hooks (`HttpAsyncHook`, `KiotaRequestAdapterHook`) sharing one event loop within a single worker slot; best for many concurrent I/O ops (pagination, request multiplexing via `asyncio.gather`/`Semaphore`) or when no deferrable operator exists.

```python
from airflow.sdk import dag, task
from airflow.providers.http.hooks.http import HttpAsyncHook

@dag(schedule=None)
def async_http_operator_dag():
    @task
    async def get_op():
        hook = HttpAsyncHook(http_conn_id="http_conn_id", method="GET")
        async with ClientSession() as session:
            response = await hook.run(session=session, endpoint="get")
            return await response.json()
    get_op()
```

Avoid async for long waits (wastes the held slot); avoid deferral for many short/frequent waits (defer/resume overhead). Dynamic Task Mapping uses N worker slots/scheduler-tracked instances vs async's single shared slot.

## 5. Executable Bundle Spec (basics)

Lets non-Python SDKs (Go, Rust, C++, Zig) ship DAGs as a single self-contained executable consumed by `airflow.sdk.coordinators.executable.ExecutableCoordinator`. A bundle = the native executable + appended footer: `[binary][embedded source][airflow-metadata.yaml][64-byte trailer]`. Trailer holds `source_len`, `metadata_len`, `footer_ver`, `binary_sha256` (integrity over the binary region only), and magic `"AFBNDL01"`. Scanner reads last 64 bytes, verifies magic -> hash -> parses metadata; unrecognized manifest keys are ignored for forward-compat. Metadata YAML declares `sdk.language/version/supervisor_schema_version`, `source` filename, and `dags: {dag_id: {tasks: [...]}}`. Deployed as-is (executable bit required) under `executables_root` dirs configured in `[sdk] coordinators`; no extraction/cache dir needed — exec'd directly with `--comm=<addr> --logs=<addr>`. Compressors (UPX) unsupported; code signing is a separate deployment concern.

## 6. ResumableJobMixin (added 3.3)

Crash-safety mixin for **synchronous** operators that submit a long-running external job and poll for completion — not a replacement for deferrable operators (use deferrable when a Triggerer is available). Persists the external job ID to `task_state_store` before polling so a worker crash/restart reconnects to the existing job instead of resubmitting.

```python
from airflow.sdk import BaseOperator, ResumableJobMixin
from pydantic import JsonValue

class MyBatchOperator(ResumableJobMixin, BaseOperator):
    external_id_key = "batch_job_id"          # default: "remote_job_id"
    def execute(self, context):
        return self.execute_resumable(context)
    def submit_job(self, context) -> JsonValue: ...
    def get_job_status(self, external_id, context) -> str: ...
    def is_job_active(self, status: str) -> bool: ...
    def is_job_succeeded(self, status: str) -> bool: ...
    def poll_until_complete(self, external_id, context) -> None: ...
    def get_job_result(self, external_id, context): ...
```

Retry logic: active job -> reconnect via `poll_until_complete`; succeeded -> return `get_job_result` immediately; failed -> resubmit fresh job. Opt out per-instance with `durable=False` (always resubmits, no state-store I/O). Never rename `external_id_key` on a deployed operator with in-flight retries — breaks crash-safety for those instances.
