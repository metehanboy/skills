# Airflow 3.2.0 Quick Reference — CLI, Config, Operators, Templates, Migration

## 1. CLI Command Groups + Env Var Convention

**Top-level groups** (`airflow <GROUP> ...`): `api-server`, `assets`, `backfill`, `cheat-sheet`, `config`, `connections`, `dag-processor`, `dags`, `db`, `db-manager`, `info`, `jobs`, `kerberos`, `plugins`, `pools`, `providers`, `rotate-fernet-key`, `scheduler`, `standalone`, `tasks`, `teams`, `triggerer`, `variables`, `version`.

Common sub-commands: `dags list/trigger/pause/unpause/show/reserialize/backfill`, `tasks test/list/render/clear/states-for-dag-run`, `connections add/get/list/import/export/test`, `variables set/get/list/import/export`, `db migrate/upgrade/downgrade/clean/check`, `config get-value/list/lint/update`, `providers list/hooks/executors/auth-managers`. Provider packages contribute extra commands (e.g. Celery, Kubernetes, Edge, FAB `users`/`roles`).

**Env var naming convention:**
```
AIRFLOW__{SECTION}__{KEY}=value
```
Overrides `airflow.cfg` `[SECTION] KEY = value`. Example: set `dags_folder` in `[core]`:
```bash
export AIRFLOW__CORE__DAGS_FOLDER=/opt/airflow/dags
```
Variants:
- `AIRFLOW__{SECTION}__{KEY}_CMD` — value is the stdout of a shell command (subset of keys only).
- `AIRFLOW__{SECTION}__{KEY}_SECRET` — value is fetched from the configured secrets backend.
- `AIRFLOW_CONN_{CONN_ID}` — defines a connection via URI (e.g. `AIRFLOW_CONN_MY_DB=postgres://...`).
- `AIRFLOW_VAR_{KEY}` — defines an Airflow Variable.
- `AIRFLOW_HOME` — root dir for Dags/logs/config (default parent for everything).

## 2. Configuration File

- File: `airflow.cfg`, located under `$AIRFLOW_HOME` (default `~/airflow/airflow.cfg`).
- Organized into sections like `[api]`, `[core]`, `[api_auth]`, `[webserver]`/`[api server]`, `[scheduler]`, `[database]`, etc.
- Precedence: env var (`AIRFLOW__SECTION__KEY`) > `airflow.cfg` value > Airflow default.
- Best practice: for security, scope config via component-specific env vars rather than one shared file across all components (e.g., DB conn strings/Fernet key only to components needing them; JWT signing secret must be consistent across Scheduler + API Server).
- Utility: `airflow config get-value <section> <key>`, `airflow config list`, `airflow config lint`, and `airflow config update [--fix]` (checks/fixes config for Airflow 3 compatibility during upgrade).

## 3. Common Built-in Operators/Hooks

Note: as of Airflow 3, most "core" operators moved out of `airflow-core` into the separate `apache-airflow-providers-standard` package.

| Operator/Hook | Purpose |
|---|---|
| `BashOperator` | Run a bash command |
| `PythonOperator` / `@task` | Run a Python callable (TaskFlow) |
| `EmptyOperator` | No-op placeholder / DAG structuring |
| `BranchPythonOperator` | Conditional branching between tasks |
| `ShortCircuitOperator` | Skip downstream tasks based on condition |
| `TriggerDagRunOperator` | Trigger another DAG run |
| `ExternalTaskSensor` | Wait on another DAG/task's state |
| `FileSensor` | Wait for a file to appear |
| `PythonSensor` | Wait based on a Python callable's truthiness |
| `SqlSensor` | Wait based on a SQL query result |
| `SQLExecuteQueryOperator` (common.sql) | Generic SQL execution against any DbApiHook-based conn |
| `PostgresHook` / `MySqlHook` | DB API hooks for Postgres/MySQL |
| `HttpOperator` / `HttpHook` | Make HTTP requests |
| `S3Hook` / `S3CreateObjectOperator` (amazon) | AWS S3 interactions |
| `GCSHook` / `GCSToGCSOperator` (google) | GCS interactions |
| `BigQueryInsertJobOperator` (google) | Run BigQuery jobs |
| `SlackWebhookOperator` / `SlackAPIOperator` | Post messages to Slack |
| `DockerOperator` | Run a task in a Docker container |
| `KubernetesPodOperator` | Run a task as a k8s pod |
| `EmailOperator` | Send email |

## 4. Useful Jinja Template Variables / Macros

**Core variables:**
- `{{ ds }}` — logical date as `YYYY-MM-DD` (only available if DagRun has a `logical_date`; **not** present for asset-triggered DAGs)
- `{{ ds_nodash }}` — `YYYYMMDD`
- `{{ ts }}` / `{{ ts_nodash }}` / `{{ ts_nodash_with_tz }}` — timestamp variants
- `{{ data_interval_start }}` / `{{ data_interval_end }}` — real interval boundaries (prefer over `ds`/logical_date for slicing data)
- `{{ ti }}` / `{{ task_instance }}` — current `TaskInstance` (e.g. `ti.hostname`, `ti.try_number`)
- `{{ dag }}`, `{{ task }}` — current `DAG` / `BaseOperator` objects (e.g. `task.owner`)
- `{{ dag_run }}` — current `DagRun`; use `dag_run.run_id` for uniqueness (works even without logical_date, e.g. asset-triggered DAGs)
- `{{ params }}` — dict of user-defined + DAG-run-conf params
- `{{ var.value.<key> }}` / `{{ var.json.<key> }}` — Airflow Variables (`var.value.get('k','fallback')` for dotted keys)
- `{{ conn.<conn_id>.login/password/host }}` / `{{ conn.<conn_id>.extra_dejson.<field> }}` — Airflow Connections
- `{{ macros }}` — namespace for macro library

**Filters:** `{{ logical_date | ds }}`, `| ds_nodash`, `| ts`, `| ts_nodash`

**Macros:** `macros.datetime`, `macros.timedelta`, `macros.dateutil`, `macros.time`, `macros.uuid`, `macros.random`, plus Airflow-specific: `macros.ds_add(ds, days)`, `macros.ds_format(ds, in_fmt, out_fmt)`, `macros.datetime_diff_for_humans(dt, since=None)`.

**Example usage in a task:**
```python
BashOperator(
    task_id="print_context",
    bash_command="echo 'Run: {{ dag_run.run_id }} interval_start: {{ data_interval_start }} ds_plus5: {{ macros.ds_add(ds, 5) }}'",
)
```

**Important Airflow 3 note:** Asset-triggered DAGs have no `logical_date`, so `ds`, `ds_nodash`, and derived vars are unavailable — use `dag_run.run_id`/`data_interval_*` instead.

## 5. Airflow 2 -> 3 Migration Checklist (Breaking Changes)

**Architecture:**
- [ ] Workers no longer access the metadata DB directly — all access goes through the new **Execution API** (Task Execution Interface); direct DB sessions/models in task code are removed.
- [ ] `airflow.sdk` is now the primary public interface for DAG authors (replacing many `airflow.models`/direct imports).
- [ ] Custom operators/hooks using direct DB sessions must migrate to: (a) Airflow Python Client / REST API (recommended), or (b) `PostgresHook`/`MySqlHook` direct-to-metadata-DB as a **discouraged, will-break-in-3.2+** workaround.

**Removed / replaced features:**
- [ ] **SubDAGs** removed — use TaskGroups, Assets, Data-Aware Scheduling.
- [ ] **SequentialExecutor** removed — use LocalExecutor (+ SQLite for local dev).
- [ ] **CeleryKubernetesExecutor / LocalKubernetesExecutor** removed — use multiple-executor configuration.
- [ ] **SLAs** removed — replaced by Deadline Alerts (see best-practices.md).
- [ ] **`--subdir`/`-S` CLI flag** removed — superseded by Dag Bundles.
- [ ] **REST API v1** (`/api/v1`) removed — use stable `/api/v2` (FastAPI-based).
- [ ] Removed context/template variables (will error if used): `tomorrow_ds`, `tomorrow_ds_nodash`, `yesterday_ds`, `yesterday_ds_nodash`, `prev_ds`, `prev_ds_nodash`, `prev_execution_date`, `prev_execution_date_success`, `next_execution_date`, `next_ds`, `next_ds_nodash`, `execution_date`.

**Default behavior changes:**
- [ ] `catchup_by_default` now `False` by default.
- [ ] `create_cron_data_intervals` now `False` by default -> `CronTriggerTimetable` used instead of `CronDataIntervalTimetable`.
- [ ] **Simple Auth Manager** is now the default `auth_manager` (was FAB). To keep FAB: install FAB provider, set `auth_manager = airflow.providers.fab.auth_manager.fab_auth_manager.FabAuthManager`.
- [ ] Auth-manager routes now prefixed with `/auth` (e.g. OAuth redirect URLs like `/oauth-authorized/google` -> `/auth/oauth-authorized/google`).

**Component/packaging changes:**
- [ ] Common operators/sensors (`BashOperator`, `PythonOperator`, `ExternalTaskSensor`, `FileSensor`, etc.) moved out of core into `apache-airflow-providers-standard` — must install separately.
- [ ] Webserver replaced by generic **API server**: start with `airflow api-server` (was `airflow webserver`).
- [ ] **Dag Processor** must be started as its own independent process, even in dev: `airflow dag-processor`.
- [ ] Custom `webserver_config.py` referencing `from airflow.www.security import AirflowSecurityManager` must switch to `from airflow.providers.fab.auth_manager.security_manager.override import FabAirflowSecurityManagerOverride`.
- [ ] Flask-AppBuilder plugin hooks (`appbuilder_views`, `appbuilder_menu_items`, `flask_blueprints`) need the FAB provider (compat layer) or should be converted to the new plugin interface (`external_views`, `fastapi_apps`, `fastapi_root_middlewares`).
- [ ] Helm chart: config keys under `webserver` renamed to `apiServer`; many params renamed/removed.

**Upgrade steps (mechanical):**
- [ ] Be on Airflow >=2.7 before upgrading; verify Python version supported.
- [ ] Back up metadata DB before migrating.
- [ ] Clean DB first (`airflow db clean`) — schema migration is slow on large/dirty DBs.
- [ ] Ensure no Dag processing errors (`airflow dags reserialize` should run clean).
- [ ] Run `airflow config update` (optionally `--fix`) to detect/fix Airflow-3-incompatible config.
- [ ] Run `airflow db migrate` for schema migration.
- [ ] Verify SSO/OAuth/LDAP still works post-upgrade if configured.

## 6. Public Interface Stability (safe for plugin/DAG authors)

**Safe to rely on (semver-governed public interface):**
- `airflow.sdk` namespace — the official public interface (AIP-72): `dag()`, `task()`, `asset()`, `setup()`, `task_group()`, `teardown()`, `chain()`, `chain_linear()`, `cross_downstream()`, `get_current_context()`, `get_parsing_context()`, `Connection`, `Variable`, `XCom`.
- Stable REST API (`/api/v2`) and the official Python Client (`airflow-client-python`).
- Base classes for extension points: `BaseOperator`/Hooks, `BaseExecutor` (interface only), `BaseTrigger`, `Timetable`, `BaseAuthManager` (interface only), `BaseSecretsBackend`, `TaskDecorator`, `ListenerManager` hooks, Extra Links, Cluster Policies, Lineage.
- Writing new operators, hooks, plugins, providers, timetables, triggers, listeners, secrets backends, auth managers, executors (subclassing base classes).

**NOT safe / not public — may change anytime:**
- Direct metadata database access or DB schema (schema is an internal detail, not an API) — workers can no longer reach it at all; use Task Context methods (`ti.get_dr_count()`, `ti.get_dagrun_state()`, `get_task_states()`), REST API, or Python Client instead.
- Concrete built-in executor implementations (`KubernetesExecutor`, `LocalExecutor`, etc.) — only the `BaseExecutor` interface is public; subclassing a concrete executor can break on minor/patch releases.
- Concrete auth manager implementations (e.g. `FabAuthManager`) — only `BaseAuthManager` interface is public.
- Web UI HTML/DOM structure — no backwards-compat guarantees.
- Any Python class/method not explicitly documented as public, and anything prefixed `_`/`__`.
- CLI output format/flags — usable but not guaranteed stable for programmatic use; prefer the Stable REST API for automation.
