# Airflow 3.2.x Testing, Debugging & Performance Reference

## 1. Testing/Debugging a DAG Locally

**`dag.test()` — run a whole DAG in one process (fail-fast, no executor needed by default)**

Add to the bottom of the DAG file:
```python
if __name__ == "__main__":
    dag.test()
```
- Works with any DB (even local SQLite); runs all tasks serially in one process — fails fast.
- `use_executor=True` runs it through the configured executor instead of inline.
- `execution_date=...` to test a specific logical date.
- `mark_success_pattern="regex"` auto-marks matching `task_id`s as success (skip sensors/cleanup while testing):
```python
run = dag.test(mark_success_pattern="wait_for_.*|cleanup")
print(run.get_task_instance("collect_stats").xcom_pull(task_id="collect_stats"))
```

**IDE debugging / breakpoints**
- Add the same `if __name__ == "__main__": dag.test()` block, then run/debug the file directly in your IDE (set breakpoints as normal — it's a single process).
- Command-line pdb: `python -m pdb <dag_file>.py`, then `b <line>`, `c` to continue, inspect vars by name at the breakpoint.

**CLI test commands** (no DB state is written by either):
```bash
# Test one task instance in isolation, logs to stdout
airflow tasks test <dag_id> <task_id> [logical_date_or_run_id]
airflow tasks test tutorial print_date 2015-06-01

# Useful flags
airflow tasks test dag_id task_id -m          # -m/--post-mortem: open pdb on uncaught exception
airflow tasks test dag_id task_id --map-index N
airflow tasks test dag_id task_id --env-vars '{"KEY":"value"}'

# Test an entire DAG run locally (no DB state written)
airflow dags test <dag_id> [logical_date]
airflow dags test <dag_id> -c '{"key":"val"}'         # pass conf
airflow dags test <dag_id> --use-executor              # run via configured executor instead of inline
airflow dags test <dag_id> --save-dagrun output.png     # render the run's graph (also .dot)
airflow dags test <dag_id> -f /path/to/dag.py           # test from a specific file, bypassing bundle lookup
```

**Sanity/parse checks**
```bash
airflow dags list                       # confirm DAG parses & is discovered
airflow dags show <dag_id>              # graphviz structure, --imgcat for terminal preview, --save file.png
airflow dags list-import-errors --output=json | jq -e 'select(type=="array" and length==0)'  # CI gate for parse errors
```

## 2. Performance Tuning

**Parsing / scheduler tuning knobs:**
- Config: `core.max_active_tasks_per_dag`, `core.max_active_runs_per_dag` (overridable per-DAG via `max_active_tasks`/`max_active_runs`); per-task `max_active_tis_per_dag`, `pool`, `priority_weight`, `queue`.
- More throughput: run multiple schedulers (Scheduler HA).
- **Large DAG counts (>1000 files):** set `dag_processor.file_parsing_sort_mode = modified_time` and raise `dag_processor.min_file_process_interval` to 600-6000s+. Caveat: if a DAG is defined via an imported helper module, changes to the helper won't be picked up until the *importing* file's mtime changes.
- **Per-file parse timeout override:** define `get_dagbag_import_timeout(dag_file_path)` in `airflow_local_settings.py` to return a custom timeout (or `<=0` for none) per file.
- **Disappearing DAGs symptom → causes:** total parse time exceeding `core.dagbag_import_timeout` (fix: reduce top-level code, external calls, complex dynamic generation at parse time), unstable dynamically-generated DAG IDs, misconfigured `file_parsing_sort_mode`/`parsing_processes`/`scheduler.parsing_cleanup_interval`, git-sync symlink/mtime issues, clock drift >1s between nodes.
- **Memory profiling:** enable via `[profiling] memray_trace_components = scheduler,dag_processor,api` (or env `AIRFLOW__PROFILING__MEMRAY_TRACE_COMPONENTS`), restart component, run workload, then `memray flamegraph <component>_memory.bin`. Dev-only — significant overhead, large profile files.

**API/UI performance:** add custom DB indexes for slow list endpoints (inspect via `EXPLAIN`; match `order_by` columns; drop custom indexes before DB upgrades, reapply after). Enable HTTP/2 at the reverse proxy (Nginx `listen 443 ssl http2;`) to remove the 6-connections-per-origin browser bottleneck on chatty views like Grid.

## 3. Common Troubleshooting Gotchas

- **Task marked failed by something other than the executor** — check: DAG failed to parse on worker (raise `core.dagbag_import_timeout` / `dag_processor.dag_file_processor_timeout`), task queued longer than `scheduler.task_queued_timeout`, heartbeat timeout, manual UI/API state change.
- **Task killed by signal:** SIGTERM(-15) usually = `dagrun_timeout` hit; SIGKILL(-9) usually = OOM (worker itself may die too, tasks then fail after missed heartbeat).
- **Leftover `supervisor` processes under high concurrency:** tune `workers.socket_cleanup_timeout` (socket EOF missed).
- **Task not scheduled** — checklist: DAG parses (`airflow dags list`/`dags show`), file contains literal strings `airflow` and `DAG`, `start_date`/`schedule` correct, upstream deps met (`depends_on_past`, `wait_for_downstream`), DagRun actually active, `max_active_tasks`/`max_active_runs` not saturated.
- **No task logs in UI:** task stuck in `queued` past `scheduler.task_queued_timeout` → marked failed with no logs. Mitigate with `retries`.
- **DAG version inflation:** caused by non-deterministic values (`datetime.now()`, `random`, env vars, file reads) in DAG/Task constructor args evaluated at parse time — move to Jinja templates/`execute()`. Controlled by `dag_processor.dag_version_inflation_check_level` (`off`/`warning`/`error`); catch earlier with ruff rule AIR302.
- **MySQL "Server has gone away":** set `database.sql_alchemy_pool_recycle`.
- **`TemplateNotFound`:** paths resolve relative to the DAG file; add dirs via `template_searchpath`.
- **Jinja macros can't nest** in `user_defined_macros` — put the macro directly in the templated field instead.
- **Connection test disabled by default** — toggle via `core.test_connection`; build a "Canary DAG" task using `BaseHook.get_hook(conn_id).test_connection()` to monitor externally.
