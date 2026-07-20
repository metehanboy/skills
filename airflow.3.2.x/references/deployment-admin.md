# Airflow 3.2.x Production Administration Reference

## 1. Production Deployment Checklist

**Database**: Default SQLite is test-only. Configure external DB via `[database] sql_alchemy_conn = my_conn_string` (Postgres/MySQL). Run `airflow db migrate` (replaces deprecated `airflow db upgrade`, safe to re-run).

**Multi-node / executor**: Default is `LocalExecutor`. For multi-node, use `KubernetesExecutor` or `CeleryExecutor`. Airflow only sends "run task X of dag Y" instructions — it does not ship DAG files/config to nodes. Use **DAG Bundles** (e.g. `GitDagBundle`) for DAG sync/versioning across nodes. Restrict sensitive config (JWT signing keys, DB creds, Fernet key) to only the components needing them.

**Logging**: For disposable/ephemeral nodes, use remote/distributed log storage (S3, GCS, Stackdriver, Elasticsearch, CloudWatch) — logs only land there after task completion; running-task logs are streamed live via UI.

**Configuration**: Prefer env vars `AIRFLOW__{SECTION}__{KEY}` for per-deployment config (DB, secrets). Values can also be derived from shell commands via `_cmd` suffix (e.g. `sql_alchemy_conn_cmd`).

**Scheduler uptime**: Configure a health check to detect scheduler heartbeat staleness (see §4 below).

**Container/Helm**: Use the official Docker image and the official Helm chart for consistent, repeatable deploys.

**Live upgrades (zero-downtime)**:
- Safe only when no DB schema changes occur (patch releases, or reviewed adjacent minor releases).
- Webserver/Triggerer: rolling restart if run with multiple replicas.
- DAG processor: not horizontally scaled per folder; safe to stop/start (non-critical component).
- Local executor: cannot upgrade scheduler without killing tasks — pause DAGs or kill+retry.
- Celery executor: drain workers (`TERM` signal), monitor via Flower until 0 running tasks, upgrade, then rolling-restart scheduler.
- Kubernetes executor: rolling-restart scheduler/triggerer/webserver; workers are auto-adopted.
- Helm chart implements most of these rolling-upgrade patterns already.

**Kerberos**: Run `airflow kerberos` (token refresher) in a separate container/sidecar from the worker; only the sidecar has Keytab access; both share a volume for the refreshed token.

**GCP security**: Use IAM/service accounts (Workload Identity on GKE) rather than network segmentation; prefer impersonation over storing SA keys in secrets backend; use `ComputeEngineHook` over raw SSHHook.

## 2. Scheduler, Pools, Priority Weight, Serialization, DAG Bundles, Cluster Policies

### Scheduler
- Runs `airflow scheduler`; uses serialized DAGs (not raw files) for scheduling decisions — enables HA.
- **HA scheduling**: multiple schedulers coordinate purely through the metadata DB (no Raft/consensus tool); a critical section uses row-level locks (`SELECT ... FOR UPDATE`) on the pool table when enqueuing tasks. Fully supported: **PostgreSQL 12+, MySQL 8.0+**. MariaDB <10.6.0 and MSSQL are not reliable/tested for multi-scheduler.
- Scheduler schedules up to available pool slots per loop — priority weight only matters when more tasks are ready than slots in a batch, so low-priority tasks can occasionally run before high-priority ones in the same batch.
- **Tuning knobs** (`[scheduler]`): `max_dagruns_to_create_per_loop`, `max_dagruns_per_loop_to_schedule` (throughput vs. large-DAG fairness), `max_tis_per_query` (≤ `core.parallelism`), `scheduler_idle_sleep_time`, StatsD reporting intervals, orphan/dead-scheduler detection interval, `scheduler_health_check_threshold`.
- **Resource bottlenecks**: DB connections (use **PgBouncer** for Postgres — Helm chart supports it out of the box), CPU (scales ~linearly by adding schedulers), working memory (not total memory).

### Pools
- Limit parallelism on arbitrary task sets. Managed in UI (Admin -> Pools); named, with slot count; can include deferred tasks in slot accounting.
- Assign via `pool="name"` on a task; unassigned tasks use `default_pool` (128 slots, cannot be removed but can be resized).
- `pool_slots` (default 1) lets a "heavy" task consume multiple slots vs. lighter tasks — useful to prevent resource contention without separate pools.

### Priority Weight
- `priority_weight` (default 1, higher = higher priority) combined via `weight_rule`:
  - `downstream` (default): weight = sum of all downstream descendants — favors upstream tasks completing first across multiple runs.
  - `upstream`: weight = sum of ancestors — favors downstream/per-run completion.
  - `absolute`: exact value only, also faster DAG parsing for very large DAGs.
- Max/min value: +/-2,147,483,647 (32-bit).
- Custom weighting: extend `PriorityWeightStrategy`, register via plugin's `priority_weight_strategies`, then set `weight_rule=<instance_or_classpath>` on a task (experimental feature).

### DAG Serialization
- Mandatory since Airflow 2.0 — DAG processor parses/serializes DAGs to JSON in `SerializedDagModel`; webserver/scheduler read serialized DAGs (webserver never re-parses files, loads DAGs on-demand -> faster startup, lower memory).
- Optional: store source code in DB (`DagCode`) for a fully file-independent webserver; rendered template fields stored in `RenderedTaskInstanceFields`, pruned by `num_dag_runs_to_retain_rendered_fields`.
- Key config (`[core]`): `min_serialized_dag_update_interval=30`, `num_dag_runs_to_retain_rendered_fields=30`, `compress_serialized_dags=False` (disables DAG dependency view when True).
- **Airflow 3.1+**: versioned serialization contract (`__version`, `client_defaults`) decouples Task SDK from server components; default-value precedence: schema defaults -> client_defaults -> dag.default_args -> partial args (mapped ops) -> explicit task values.

### DAG File Processing
- `DagFileProcessorManager` (via `airflow dag-processor`) loops: detect new/changed files (`refresh_interval`), skip recently processed (`min_file_process_interval`), spawn `DagFileProcessorProcess` per file up to `parsing_processes`.
- `DagFileProcessorProcess` bounded by `dag_file_processor_timeout` and `dagbag_import_timeout`.
- Tuning: avoid heavy top-level DAG code/imports/external calls (see best-practices.md); use local/fast filesystem (embed DAGs in image or GitSync beats slow distributed FS like EFS unless IOPS increased); PgBouncer for DB; adjust `min_file_process_interval` and `parsing_processes` for CPU/latency trade-off; `file_parsing_sort_mode`.

### DAG Bundles (new concept in Airflow 3)
- Replaces the flat "DAGs folder" — a bundle groups DAG files + resources, can be versioned, and Airflow can pin a DAG run to a specific bundle version for the whole run.
- Types: `LocalDagBundle` (no versioning), `GitDagBundle` (git-based, versioned), `S3DagBundle`, `GCSDagBundle` (no versioning).
- Configure via `[dag_processor] dag_bundle_config_list` (JSON list of `{name, classpath, kwargs}`); default local bundle can be kept alongside others. Supports custom `view_url_template` (URL-safety checked). Custom bundles extend `BaseDagBundle` (`path`, `get_current_version`, `refresh` abstract; `initialize`/`view_url` optional; bundle must self-lock for concurrent access). **Triggerer does not initialize DAG bundles** — custom triggers must be importable from `sys.path`, not sourced from a bundle.

### Cluster Policies
- `dag_policy(dag)`, `task_policy(task)` — run at DagBag load time, can mutate or raise `AirflowClusterPolicyViolation` (blocks load, shows as import error) or `AirflowClusterPolicySkipDag` (silently skips, no import error).
- `task_instance_mutation_hook(task_instance)` — runs on the worker just before execution, per-run only (cannot alter `priority_weight` here, it's computed dynamically).
- Also: `pod_mutation_hook(pod)` and `get_airflow_context_vars(context)`.
- Configure via `airflow_local_settings.py` (e.g. `$AIRFLOW_HOME/config/`) or a setuptools entrypoint group `airflow.policy` using pluggy `@hookimpl`.
- Policy-set attributes override DAG-file values. Common patterns: enforce tags/owners, cap timeouts, route to queues, aggregate multiple rule violations into one exception.

## 3. Kubernetes

- Use the official **Helm chart** (built on official Docker image).
- **KubernetesExecutor**: runs each task as its own pod.
- **KubernetesPodOperator**: creates arbitrary pods.
- **Pod Mutation Hook**: define `pod_mutation_hook(pod: V1Pod)` in `airflow_local_settings.py` to alter pod specs (e.g. inject sidecars/init containers) before scheduling, applies to both KubernetesExecutor and KubernetesPodOperator pods.
- API server on K8s (uvicorn, default): single long-lived process per pod, no rolling worker restart — periodically restart pods (`kubectl rollout restart deployment ...`) to avoid memory growth; or switch `server_type=gunicorn` (Unix-only) for in-process rolling worker recycling via `worker_refresh_interval`/`worker_refresh_batch_size`.
- Use CLI-based liveness probes for scheduler, HTTP readiness probe for webserver/API server (see §4).

## 4. Logging, Monitoring, Metrics, Callbacks, Health Checks

### Logging
- `FileTaskHandler` writes per-task logs; remote logging supported for S3/GCS/WASB/HDFS/OSS — enable `[logging] remote_logging=True`, `remote_base_log_folder`, `delete_local_logs=True` to purge local copies after upload.
- Log path pattern: `dag_id=.../run_id=.../task_id=.../attempt={try}.log` (mapped tasks add `map_index=`), adjustable via `log_filename_template`.
- Write logs via `self.log` (operators), `print()`, or `logging.getLogger(__name__)`.
- Log grouping (CI-style fold/unfold) via `::group::` / `::endgroup::` print markers.
- Real-time log serving: HTTP server on `worker_log_server_port` (8793) / `triggerer_log_server_port` (8794), signed by `[api] secret_key`; Gunicorn-based; triggerer can disable via `--skip-serve-logs`.
- Recommended architecture: FluentD -> Elasticsearch/Splunk for logs; StatsD -> Prometheus for metrics.

### Metrics
- **StatsD**: `pip install 'apache-airflow[statsd]'`; `[metrics] statsd_on=True, statsd_host, statsd_port=8125, statsd_prefix=airflow`; supports custom client via `statsd_custom_client_path`.
- **OpenTelemetry**: `pip install 'apache-airflow[otel]'`; `[metrics] otel_on=True, otel_host, otel_port=8889, otel_prefix, otel_interval_milliseconds=30000, otel_service, otel_ssl_active` — requires an OTel Collector; SDK also configurable via standard `OTEL_EXPORTER_OTLP_*` env vars.
- Filter with `metrics_allow_list` / `metrics_block_list` (comma-separated prefixes: scheduler, executor, dagrun, pool, triggerer, celery).
- Rename/transform stat names via `[metrics] stat_name_handler` pointing to a function `(stat_name: str) -> str`.
- Key metric families: counters (task/dag starts/ends, heartbeats, parsing failures, orphan adoption, critical-section lock contention), gauges (pool open/queued/running/deferred slots, executor slots, dag-file parse duration, scheduled/queued/running tasks per DAG), timers (task run duration, scheduled->queued and queued->running latency, dagrun success/failure duration, scheduler critical-section/loop duration).

### Callbacks
- `on_success_callback`, `on_failure_callback`, `on_execute_callback`, `on_retry_callback`, etc., settable at DAG, `default_args`, or task level; accept a list of callables since 2.6.0.
- Only fire on worker-driven state changes, not CLI/UI-driven changes. Errors inside callbacks land in **DAG processor logs** (`$AIRFLOW_HOME/logs/dag_processor/latest/...`), not task logs.
- DAG-level callback context (3.2.0+): failure->latest failed task; timeout->latest started-unfinished task; deadlock->next-due-but-blocked task; success->latest succeeded task.
- Notifiers can be passed directly as callback values (e.g. `on_failure_callback=MyNotifier(message=...)`).
- **Deadline Alerts**: see best-practices.md — new callback type using `AsyncCallback` (triggerer) / `SyncCallback` (executor) via a DAG's `deadline` param.

### Health Checks
- `GET /api/v2/monitor/health` — JSON status for `metadatabase`, `scheduler`, `triggerer`, `dag_processor` (each "healthy"/"unhealthy" based on heartbeat age vs `scheduler_health_check_threshold`, default 30s; only one live scheduler needed for "healthy" in HA). HTTP 200 response code itself does **not** indicate health — inspect the body. Prefer `api/v2/version` for pure webserver liveness to avoid coupling to DB/scheduler.
- **Scheduler Health Check Server**: independent per-scheduler `/health` endpoint; enable via `[scheduler] enable_health_check=True`, port `scheduler_health_check_server_port` (default 8974) — returns 200/503, good for K8s `livenessProbe`.
- CLI checks: `airflow jobs check --job-type SchedulerJob --local` (or `--allow-multiple --limit N` for HA), `airflow db check`.
- Celery: Flower for HTTP monitoring; `celery ... inspect ping` CLI (requires `[celery] worker_enable_remote_control=True`).

## 5. Other admin topics (brief)

- **Plugins** — drop files in `plugins/` folder; Airflow 3.1 adds `fastapi_apps`, `fastapi_root_middlewares`, `external_views`, `react_apps` (replacing Flask-AppBuilder views/blueprints, which now need the FAB provider compat layer); lazy-loaded by default (`lazy_load_plugins=False` to eager-load); restart webserver/scheduler after changes.
- **Modules management** — put shared code under a unique top-level package name (avoid clashing with `airflow`, `logging`, etc.); DAGs/config/plugins folders auto-added to `sys.path`; plugin `.py` files are imported by bare filename into `sys.modules` at any depth (name-collision risk with PyPI packages, e.g. `hdfs.py`); never use relative imports in DAGs.
- **Listeners** — pluggy-based hooks (`on_dag_run_*`, `on_task_instance_*`, asset/import-error events) registered via a plugin's `listeners` list; global (not per-DAG), can slow the whole instance if misbehaving.
- **Lineage** — experimental `HookLineageCollector`/`HookLineageReader` for AIP-60 asset lineage from within hooks, registered via plugin.
