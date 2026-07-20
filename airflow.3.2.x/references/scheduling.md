# Airflow 3.2.x Scheduling & DAG-Structure Reference

## 1. Terminology: Airflow 3 changes
- **Asset** replaces **Dataset** (renamed in 3.0). `from airflow.sdk import Asset`.
- Import surface: use `airflow.sdk` for `DAG`, `Asset`, `AssetAlias`, `task`, `asset`, `dag`, `timezone`, `BaseOperator`, `BaseSensorOperator`, `Context`, `StartTriggerArgs`, `get_parsing_context`, `CronPartitionTimetable`, `PartitionedAssetTimetable`, partition mappers.
- New in 3.2: `DeltaTriggerTimetable`/`CronTriggerTimetable`/`MultipleCronTriggerTimetable` ("trigger" timetables, no data interval — `data_interval_start == data_interval_end`) vs. legacy `DeltaDataIntervalTimetable`/`CronDataIntervalTimetable` ("data interval" timetables). Prefer trigger timetables for intuitive scheduling behavior.
- New in 3.2: **Asset partitions** (`partition_key`, `CronPartitionTimetable`, `PartitionedAssetTimetable`, partition mappers).
- New in 3.2: Python-native **async tasks** as an alternative to deferrable operators (single worker slot, shared event loop) — see `task-sdk.md`.
- `catchup` now defaults to `False`.

## 2. Cron & simple schedules
```python
from airflow.sdk import DAG
import datetime
dag = DAG("d1", schedule="0 0 * * *")
dag = DAG("d2", schedule="@daily")
dag = DAG("d3", schedule=datetime.timedelta(days=1))
```
Cron uses `croniter` extended syntax (e.g. `0 0 * * MON#1`). For anything more elaborate, write a custom Timetable.

## 3. Built-in Timetables (recommended over raw cron/timedelta for precision)
```python
from airflow.timetables.trigger import DeltaTriggerTimetable, CronTriggerTimetable, MultipleCronTriggerTimetable
from datetime import timedelta

@dag(schedule=DeltaTriggerTimetable(timedelta(days=7)))
def weekly(): ...

@dag(schedule=CronTriggerTimetable("0 1 * * 3", timezone="UTC"))
def wed_1am(): ...

@dag(schedule=MultipleCronTriggerTimetable("10 1 * * *", "40 2 * * *", timezone="UTC"))
def twice_daily(): ...
```
Both trigger timetables accept an optional `interval=timedelta(...)` to attach a static data interval ending at trigger time.

`EventsTimetable` — run after a finite, pre-known list of datetimes:
```python
from airflow.timetables.events import EventsTimetable
schedule=EventsTimetable(event_dates=[...], restrict_to_events=False)
```
**Key warning**: A *trigger* timetable does not model data interval (start==end); a *data interval* timetable does. This changes catchup/skip behavior after pausing a DAG — trigger timetables skip missed runs entirely and resume at next occurrence; data-interval timetables immediately backfill the most recent missed interval. Choose deliberately.

## 4. Custom Timetable class (plugin-registered)
```python
from airflow.timetables.base import Timetable, DagRunInfo, DataInterval
from airflow.plugins_manager import AirflowPlugin

class AfterWorkdayTimetable(Timetable):
    def infer_manual_data_interval(self, run_after) -> DataInterval: ...
    def next_dagrun_info(self, *, last_automated_data_interval, restriction) -> DagRunInfo | None: ...
    def serialize(self) -> dict: ...                 # required if __init__ takes args
    @classmethod
    def deserialize(cls, value: dict) -> "Timetable": ...
    @property
    def summary(self) -> str: ...                    # UI display

class WorkdayTimetablePlugin(AirflowPlugin):
    name = "workday_timetable_plugin"
    timetables = [AfterWorkdayTimetable]
```
**Rules**: all returned datetimes MUST be tz-aware `pendulum` objects. `restriction.earliest/latest/catchup` govern bounds. Use `DagRunInfo.interval(start, end)` shortcut. Optionally override `generate_run_id()` (max 250 chars, must be unique).
**Best practice**: access Variables/Connections as late as possible in timetable/DAG code — never at parse time.

## 5. Asset-based (data-driven) scheduling
```python
from airflow.sdk import DAG, Asset
example_asset = Asset("s3://bucket/example.csv")
with DAG("producer"):
    MyOperator(outlets=[example_asset])
with DAG("consumer", schedule=[example_asset]):
    ...
```
Shorthand for a single-task/single-asset DAG:
```python
from airflow.sdk import asset
@asset(uri="s3://asset-bucket/example.csv", schedule="@daily")
def example_asset(): ...
```
Multiple assets (AND — all must update since last run): `schedule=[a1, a2, a3]`.
Logical expressions: `schedule=(a1 & a2)`, `(a1 | a2)`, `(a1 | (a2 & a3))`.
Multi-asset output: `@asset.multi(schedule=None, outlets=[out1, out2])`.
`AssetAlias` for dynamically-resolved outlets: `outlets=[AssetAlias("name")]`, then `outlet_events[AssetAlias(...)].add(Asset(...), extra={...})`.
Combine asset + time schedule:
```python
from airflow.timetables.assets import AssetOrTimeSchedule
schedule=AssetOrTimeSchedule(timetable=CronTriggerTimetable("0 1 * * 3"), assets=(a1 & a2))
```
**Security warnings**: Asset URIs and `extra` are stored **in cleartext**, unencrypted — never put credentials there. Granting `can_create` on Assets is equivalent to granting trigger permission on all downstream DAGs depending on them (implicit trust model) — be careful in multi-tenant setups.
**Valid URI rules**: must satisfy RFC 3986 charset; case-sensitive; no `airflow://` scheme (reserved); use `x-` prefix scheme to skip semantic validation; regex/glob patterns are NOT supported for multi-asset declarations.

### Asset partitions (3.2+)
```python
from airflow.sdk import CronPartitionTimetable, asset
@asset(uri="file://incoming/team_b.csv", schedule=CronPartitionTimetable("15 * * * *", timezone="UTC"))
def team_b_player_stats(): ...

from airflow.sdk import DAG, PartitionedAssetTimetable, StartOfHourMapper
with DAG(dag_id="combine", schedule=PartitionedAssetTimetable(
    assets=asset_a & asset_b, default_partition_mapper=StartOfHourMapper()), catchup=False):
    ...
```
Access via `dag_run.partition_key`. Non-partitioned events don't trigger `PartitionedAssetTimetable` DAGs; mismatched partition keys across required upstreams skip the trigger.

## 6. Event-driven scheduling (external events)
Two approaches: (a) **push** via REST API into "queued asset events"; (b) **pull** via `AssetWatcher` + a trigger. Only triggers inheriting `BaseEventTrigger` (not plain `BaseTrigger`) are valid for scheduling.
**Warning**: never use event-driven triggers whose condition, once true, stays true (e.g. "file exists", "job succeeded") — causes infinite re-triggering.

## 7. Dynamic Task Mapping
```python
@task
def add_one(x: int): return x + 1
add_one.expand(x=[1, 2, 3])                      # simple mapping
add_one.partial(y=10).expand(x=[1, 2, 3])        # partial (static) + expand (mapped)
add.expand(x=[2, 4, 8], y=[5, 10])               # cross-product
```
Classic operators: `Op.partial(task_id=..., ...).expand(field=...)`; multi-arg: `.expand_kwargs([{...}, {...}])`.
Task groups: `@task_group` + `.expand(...)` — depth-first execution; task-mapping nested inside a mapped task group is **not permitted**; group functions can't resolve mapped values directly (must pass into a task).
Helpers: `.map(fn)` (pre-processing, plain function, use `AirflowSkipException` not `return None` to skip), `.zip(other, default=...)`, `.concat(other)`.
**Warnings**: `expand()`/`partial()` accept keyword args only; `TriggerRule.ALWAYS` cannot be used with task-generated mapping (raises parse error); only list/dict XCom values are mappable (`UnmappableXComTypePushed` otherwise); templated fields on mapped args are **not** templated; `max_map_length` (default 1024) caps expansion size; `max_active_tis_per_dag` caps concurrent mapped instances; zero-length input auto-skips the mapped task; returning a lazy proxy across XCom triggers a coercion warning — call `list()` explicitly.

## 8. Deferrable operators & triggers
```python
from airflow.sdk import BaseSensorOperator, Context
from airflow.providers.standard.triggers.temporal import TimeDeltaTrigger

class WaitOneHourSensor(BaseSensorOperator):
    def execute(self, context: Context) -> None:
        self.defer(trigger=TimeDeltaTrigger(timedelta(hours=1)), method_name="execute_complete")
    def execute_complete(self, context, event=None) -> None: return
```
Requires a running `triggerer` process. Deferral only usable in class-based operators — **not** in `PythonOperator`/TaskFlow `@task` functions. Custom `Trigger` subclasses `BaseTrigger`, implement async `run()` (must `yield TriggerEvent`, never `return`), `serialize()`. Triggers must be idempotent/side-effect-free, avoid blocking I/O, and cannot live in a Dag bundle. `start_from_trigger=True` + `StartTriggerArgs` skips the worker entirely at task start; `end_from_trigger=True` + `TaskSuccessEvent`/`TaskFailureEvent` ends the task from the triggerer without returning to a worker. 3.2 triggerer HA controls: `[triggerer] max_trigger_to_select_per_loop` and `--queues` for host affinity.

## 9. Setup / Teardown tasks
```python
create_cluster >> run_query >> delete_cluster.as_teardown(setups=create_cluster)
```
Or context manager: `with delete_cluster().as_teardown(setups=create_cluster()): [task1, task2] >> task3`.
Teardowns ignore DAG-run success by default (add `on_failure_fail_dagrun=True` to make them count). Clearing a work task clears its setup+teardown scope; teardown runs if any linked setup succeeded, even if work tasks fail; skips if setup skipped. Non-teardown tasks inside a setup's scope implicitly require `trigger_rule=ALL_SUCCESS`. Teardowns still execute even on manual DAG success/failure override (resource cleanup guarantee).

## 10. Dynamic DAG generation
```python
for config_name, config in configs.items():
    @dag(dag_id=f"dynamic_generated_dag_{config_name}", start_date=datetime(2022,2,1))
    def dynamic_generated_dag():
        @task
        def print_message(m): print(m)
        print_message(config["message"])
    dynamic_generated_dag()
```
`@dag`/`with DAG(...)` auto-register (disable via `auto_register=False`). **Best practices**: generate tasks/task-groups in a *stable, deterministic order* (avoid UI reordering); load config from env vars or a static file at parse time, not from Airflow Variables/DB in top-level code (slows parsing, loads metadata DB — see `best-practices.md`). Use `get_parsing_context().dag_id` to skip generating irrelevant DAGs during single-task execution parsing, cutting parse latency.

## 11. Timezones
Airflow stores/schedules in UTC internally; UI defaults to UTC (user-selectable). Always use tz-aware `pendulum` datetimes for `start_date`; naive datetimes are coerced using `default_timezone` (`[core] default_timezone`, default `utc`). Don't use stdlib `datetime.timezone` objects — disallowed/unreliable with DST. Cron schedules respect DST shifts; `timedelta`/`relativedelta` schedules do not adjust for DST on subsequent runs (fixed UTC offset from start).

## 12. Connections & Hooks
Connections (`conn_id`) store credentials/host info for external systems; access via Hooks (recommended, e.g. `PostgresHook` defaults to `postgres_default`), directly in code, or via Jinja: `{{ conn.<conn_id>.host }}`. Providers can define custom connection types/backends.

## 13. Serialization (advanced/custom types)
Order: primitives as-is → registered serializer in `airflow.sdk.serde.serializers` → object's own `serialize()`/`deserialize(data, version)` → `@dataclass`/`@attr.define` public fields. For Airflow-controlled classes, prefer `@attr.define`/`@dataclass`; for third-party types (e.g. `numpy.int16`), register serializer/deserializer functions with version checks; avoid circular imports by referencing classes as strings.
