# Airflow 3.2.x Security Reference

## 1. Security Model — Trust Boundaries

Airflow defines three user types:
- **Deployment Managers** — full control, all credentials, configure security. Not covered by Airflow's model for their own actions.
- **Authenticated UI users** — sub-roles: **Admin** (full access, sees audit logs, can view/modify connection secrets), **Operations** (like Admin minus permission mgmt/audit logs), **Connection configuration users** (write-only access to connection secrets — cannot view them since Airflow 3, unlike Airflow 2), **Regular/Viewer users** (no secret access).
- **Dag authors** — write DAG code; trusted to execute code on workers via connections, but NOT fully isolated from the metadata DB.

**Key architectural fact**: Since Airflow 3, workers talk to the metadata DB *only* via the Execution API using short-lived JWTs — they no longer get direct DB access. However, **perfect isolation is not achieved**: the DAG File Processor and Triggerer run user code with an in-process Execution API transport that bypasses JWT auth/scoping and may retain direct DB credentials (same Unix user as parent -> can read `/proc/<pid>/environ`, config files, secrets-manager creds). A malicious/careless DAG author's code executing there can potentially reach the DB directly. Multi-team (`[core] multi_team`) only isolates at UI/REST-API level, not at Execution-API/task level — do not treat it as strong tenant isolation.

**Implication for DAG code**: Never assume DAG code is sandboxed from credentials available to the DAG File Processor/Triggerer process. Avoid writing DAG code that reads env vars, config files, or attempts DB/session access directly (`airflow.settings.Session`, etc.) — even if "just for convenience."

## 2. Authentication, Secrets Backends, Fernet, Masking

**JWT auth (new in Airflow 3)**: Both the public REST API and the internal Execution API now use JWT tokens (`airflow.api_fastapi.auth.tokens`). This replaces Airflow 2's session/basic-auth model for internal worker communication.
- REST API: obtain token via `POST /auth/token`, send as `Authorization: Bearer <token>`; default 24h expiry, revocable via `revoked_token` table.
- Execution API: scheduler mints a short-lived (default 10 min) token per task instance (`sub`=TI UUID), auto-refreshed by `JWTReissueMiddleware`, **never revocable** (by design — not a bug).
- Signing: symmetric (`jwt_secret`, HS512 — must be explicitly set or components won't share a key) or asymmetric (`jwt_private_key_path`, RS256/EdDSA — recommended, since workers never need the private key).
- Never hardcode/log JWT secrets; recommend asymmetric signing in production configs; ensure `jwt_secret`/`AIRFLOW__API_AUTH__JWT_SECRET` is only exposed to Scheduler/API Server, not workers.

**Fernet key**: encrypts Connection passwords/extras and Variable values at rest in the metadata DB. Auto-generated at first start into `airflow.cfg` (`[core] fernet_key`), or set via `AIRFLOW__CORE__FERNET_KEY`. To rotate: set `fernet_key = new,old`, run `airflow rotate-fernet-key`, then drop the old key. Never commit a Fernet key to VCS; treat it as a top-tier secret (needed by API Server/Scheduler/Workers/DAG Processor/Triggerer).

**Secrets backends**: Configure via `[secrets] backend`/`backend_kwargs` (or per-worker `[workers] secrets_backend`) to fetch connections/variables/configs from external stores (Vault, AWS SSM, GCP Secret Manager, etc.) instead of the metastore. Lookup order: custom backend -> env vars -> metastore. Local Filesystem backend (`LocalFilesystemBackend`) is useful for dev/K8s but stores plaintext JSON/YAML/.env files on disk — never use for production secrets without external file protection.

**Masking**: Airflow auto-masks Connection passwords and any Variable/Connection-extra key matching sensitive keywords (`password`, `secret`, `token`, `api_key`, `access_token`, `private_key`, `keyfile_dict`, `service_account`, etc. — extendable via `AIRFLOW__CORE__SENSITIVE_VAR_CONN_NAMES`). Masking is **value-based** and triggers only on Connection/Variable *access* — secrets passed via XCom, environment variables (e.g., to `KubernetesPodOperator`), or printed directly are **NOT masked**. Proactively call `mask_secret()` (`airflow.sdk.log.mask_secret`) for any custom secret before it's logged, and call it *before* any output referencing the value.

## 3. SQL Injection, Audit Logs, API Security

**SQL injection**: Airflow will not treat SQL injection as a CVE unless exploitable by an actor without legitimate access to the mechanism (e.g., a user who already has legit write access to a DAG is not "attacking" by injecting SQL in their own DAG). Still use parameterized queries/hooks (avoid string-formatted SQL) as good practice — Airflow's threat model assumes DAG authors are trusted, your code shouldn't rely on that as an excuse.

**Audit logs**: Stored in the `log` table; viewable via UI (Browse -> Audit Logs) or `/eventLogs` API; requires `Audit Logs.can_read` permission (Admin/Operations only by default). Captures user actions (connection/variable/pool CRUD, DAG run triggers, task state changes), system events, and CLI commands. Custom entries can be logged via `airflow.models.log.Log`.

**API security**: Public API uses JWT (see above); configure CORS via `[api] access_control_allow_origins` etc.; enforce `maximum_page_limit` to avoid large responses; watch payload sizes on Variable/Connection POST endpoints (implement size limits at proxy layer).

## 4. Security Checklist — apply when writing DAGs/Connections/Variables

- Never hardcode passwords, tokens, API keys, or connection strings in DAG code — use Airflow Connections/Variables or a secrets backend instead.
- Never print/log raw env vars, config objects, or secret values (`os.environ`, `conf.get(...)`) — these bypass Airflow's masking.
- Call `mask_secret(value)` from `airflow.sdk.log` before logging any custom/derived secret, and do so before any output is produced.
- Do not pass secrets via plain environment variables to `KubernetesPodOperator`/similar — use K8s Secrets or Airflow Connections/Variables fetched at runtime instead.
- Avoid importing `airflow.settings.Session` or otherwise trying to access the metadata DB directly from DAG/task code — use the Execution API / Task SDK client instead.
- Name sensitive Variables/Connection-extra keys using recognized sensitive keywords (or extend `sensitive_var_conn_names`) so they get auto-masked.
- Use parameterized queries with hooks/operators rather than string-formatted SQL.
- Treat the Fernet key and JWT signing secret as top-tier secrets — never commit them, and scope them only to components that need them.
- Don't rely on `[core] multi_team` alone for cross-team secret/task isolation — it's UI/API-level only, not Execution-API-level.
- Prefer a real secrets backend (Vault/AWS SSM/GCP Secret Manager) over `LocalFilesystemBackend` in production.
- Remember that Connection-configuration users can write but not view secrets in Airflow 3 — don't design workflows assuming DAG authors can read back connection passwords via the UI/API.
