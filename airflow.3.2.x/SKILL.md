---
name: airflow
description: Apache Airflow 3.2.x DAG authoring, scheduling, best practices, testing, deployment, and security reference distilled from the official Airflow 3.2.0 and Task SDK docs. Use whenever writing, reviewing, debugging, or deploying Airflow DAGs, operators, sensors, timetables, plugins, or Airflow infrastructure config — for both new Airflow 3 code and Airflow 2-to-3 migration work.
---

# Airflow 3.2.x Skill

Source: distilled from `/docs/apache-airflow/3.2.0/` and `/docs/task-sdk/stable/` official Airflow docs. Targets Airflow 3.2.x specifically — flag any Airflow-2-only pattern found in existing code as needing migration.

## Golden rules (always apply)

1. Import DAG-authoring primitives from `airflow.sdk` (`DAG`, `dag`, `task`, `task_group`, `chain`, `Asset`, `BaseOperator`, `get_current_context`, etc.) — never `airflow.models`/`airflow.operators` directly. See `references/task-sdk.md`.
2. No DB access, network calls, `Variable.get()`, or heavy imports at DAG top level — only inside `execute()`/`@task` bodies. This is the single most common mistake and the most expensive one (multiplies against every scheduler parse cycle). See `references/best-practices.md` §1.
3. Tasks must be idempotent and atomic (safe to retry, no partial writes, no `datetime.now()` in business logic).
4. Never hardcode secrets in DAG code; never log raw env vars/config; use Connections/Variables/secrets backend and `mask_secret()`. See `references/security.md`.
5. SLAs are removed in Airflow 3 — use Deadline Alerts (`references/best-practices.md` §3). Datasets are renamed Assets (`references/scheduling.md` §5).

## When to load which reference

Pull in the specific reference file(s) below as needed — don't load all of them for a small task.

| File | Load when the task involves |
|---|---|
| `references/dag-authoring.md` | Writing/reviewing a DAG, TaskFlow (`@task`), operator instantiation, task dependencies, task groups, branching |
| `references/scheduling.md` | `schedule=`, cron, custom Timetables, Assets/data-driven scheduling, event scheduling, dynamic task mapping (`.expand`/`.partial`), deferrable operators, setup/teardown tasks, dynamic DAG generation, timezones, connections |
| `references/data-passing-sensors.md` | XComs, Variables, Params, Sensors (poke/reschedule), ObjectStoragePath, backfill, multi-team |
| `references/best-practices.md` | **Load this for almost any DAG-authoring or code-review task.** The core checklist (idempotency, top-level code, operator/hook design), custom operators, custom `@task.foo` decorators, Deadline Alerts, notifications, callbacks, tags, owner links, plugins |
| `references/testing-debugging.md` | Testing a DAG locally (`dag.test()`, `airflow tasks test`/`dags test`), IDE/pdb debugging, performance tuning, troubleshooting scheduler/task issues |
| `references/deployment-admin.md` | Production deployment, scheduler/pools/priority-weight tuning, DAG serialization, DAG Bundles, cluster policies, Kubernetes, logging/metrics/callbacks/health checks |
| `references/security.md` | Anything touching Connections, Variables, secrets backends, Fernet key, JWT auth, masking, audit logs, SQL/API security |
| `references/cli-config-reference.md` | CLI commands, `airflow.cfg`/env var config, built-in operators/hooks index, Jinja template variables/macros, **Airflow 2→3 migration checklist**, public API stability |
| `references/task-sdk.md` | The `airflow.sdk` import surface itself, deferred vs async operators, executable bundle spec (non-Python SDKs), `ResumableJobMixin` |

## Typical workflows

- **Writing a new DAG**: read `dag-authoring.md` + `best-practices.md`; check `scheduling.md` if it needs a non-trivial schedule or dynamic mapping.
- **Reviewing/auditing an existing DAG**: apply `best-practices.md` checklist + `security.md` checklist; if it looks like Airflow 2 code, check `cli-config-reference.md` §5 migration checklist.
- **DAG failing/slow/not scheduling**: `testing-debugging.md` first, then `deployment-admin.md` if it's scheduler/infra-level.
- **Writing a custom operator/sensor/timetable/notifier/plugin**: `best-practices.md` §2-3 + relevant section of `scheduling.md`.
- **Migrating Airflow 2 → 3**: `cli-config-reference.md` §5 is the authoritative checklist; cross-check DAG code against `dag-authoring.md` §3 and `scheduling.md` §1 for terminology/import changes.
