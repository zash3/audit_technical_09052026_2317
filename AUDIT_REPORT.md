# Technical & Architectural Audit — Big Data Platform

**Audit type:** Technical / Architectural  
**Date:** 09 May 2026 — 23:17  
**Auditor role:** Independent senior data platform architect  
**Branch audited:** `main` @ ef67a47  
**Scope:** Full platform — architecture, infrastructure, data engineering, governance, security, DevOps, cost/sustainability  

---

## 1. Executive Risk Summary

### Top 5 Systemic Risks (ranked by severity)

| Rank | Risk | Category |
|------|------|----------|
| 1 | **Single PostgreSQL instance is the total blast radius** — Hive metastore, Airflow, Superset, Keycloak, and 60+ platform control tables share one unguarded PG process. Its failure takes down every layer simultaneously. | Infrastructure |
| 2 | **All security controls are API-trust, not zero-trust** — RLS, masking, RBAC, and audit logging enforce only through the FastAPI layer. Direct Trino access (port 7077/8081 exposed) bypasses every control. | Security |
| 3 | **Schema migrations are silently swallowed exceptions** — `_ensure_schema()` catches seven distinct `asyncpg` exceptions with bare `pass`. A failed DDL on a production upgrade leaves the platform in a partially migrated state with no rollback and no detection. | Data Engineering |
| 4 | **No real DR exists** — The DR smoke test runs on a simulated single-machine virtual cluster. The actual 4-node MinIO EC:2 deployment is listed as "not started" in the backlog. Production resilience is documented, not validated. | Infrastructure |
| 5 | **NDMO L5 self-certification is circular** — The evidence engine queries its own tables to declare maturity level. There is no independent verification path, no steward sign-off enforcement, and no audit trail that would survive third-party scrutiny. | Governance |

**Most fragile component:** PostgreSQL. Its unplanned downtime cascades to every service, every governance record, every audit log, and every data pipeline simultaneously.

**Most underestimated risk:** The gap between API-trust security and zero-trust security. The platform has sophisticated masking, RLS, and RBAC logic — but that logic lives entirely inside FastAPI. Any operator with Trino JDBC access, any DAG that writes directly to MinIO, and any Superset SQL Lab user bypasses it completely.

---

## 2. Detailed Findings by Category

---

### 2.1 Architecture & Design

#### Finding A: PostgreSQL is an unacknowledged monolith backbone

**Observation.** A single PostgreSQL container serves six distinct concerns simultaneously: Hive Metastore schema catalog, Airflow scheduler state, Superset dashboard metadata, Keycloak auth state, the FastAPI audit log, and 60+ platform control tables covering governance, DQ, classification, privacy (DSR/RoPA/consent/breaches), RMD, architecture diagrams, lineage events, materialised view registry, and capacity forecasts.

**Why it is a problem.** These workloads have fundamentally different access patterns and failure consequences. A slow analytical DAG scan can lock rows in the same PG instance that Hive is trying to read, causing Trino queries to fail with "metastore connection timeout." A connection pool exhaustion event from Airflow can starve the FastAPI pool, making every API call return 503.

**Impact if ignored.** Any maintenance window, OOM event, or slow-query storm on PostgreSQL takes down: query processing (Hive), pipeline scheduling (Airflow), dashboards (Superset), authentication (Keycloak), and the entire control plane (FastAPI) simultaneously. The failure mode is total, not partial.

**Recommended improvement.** Minimum: separate the Hive metastore schema from the platform control tables with separate connection pools and PG containers. Medium-term: PgBouncer for connection pooling + PostgreSQL streaming replication to a hot standby.

---

#### Finding B: RLS and masking are API-trust, not zero-trust

**Observation.** Row-level security (`_apply_rls_predicate`) and column masking (`_regenerate_masked_view`) are enforced at the FastAPI control plane. Trino (port 8081 exposed), Superset SQL Lab, direct `psql`, and any Spark job writing to MinIO bypass these controls entirely.

**Why it is a problem.** A data analyst with Superset access can write raw SQL in SQL Lab that queries `iceberg.warehouse.<table>` directly, bypassing the `__masked` view and all RLS predicates.

**Impact if ignored.** Privacy controls pass a UI demo; they do not survive a technical compliance assessment. PDPL enforcement is advisory, not mandatory.

**Recommended improvement.** Short-term: restrict Trino host port exposure; force all access through FastAPI proxy. Medium-term: implement Trino OPA connector for policy enforcement at the query engine layer.

---

#### Finding C: Schema migration runs on startup with silent exception swallowing

**Observation.** `database.py:_ensure_schema()` executes all DDL statements at application startup and catches `UniqueViolationError`, `DuplicateTableError`, `UndefinedTableError`, `UndefinedColumnError`, `DuplicateObjectError`, `DuplicateFunctionError`, and `DeadlockDetectedError` with bare `pass`.

**Why it is a problem.** No version tracking, no rollback, no detection of partial failure. A failed DDL in a sequence of 200+ statements — silently swallowed — leaves the platform in an undefined schema state.

**Recommended improvement.** Replace `_ensure_schema()` with Alembic. Run `alembic upgrade head` as a one-shot init container before the API starts.

---

#### Finding D: FastAPI control plane has unchecked feature expansion

**Observation.** 90 Python modules in a single process: auth, DQ, governance, privacy, RMD, architecture, CDC, masking, RLS, lineage, NDMO, FinOps, Vault, synthetic data, sovereign RAG, agentic ops, carbon FinOps, SLA hub, WebAuthn...

**Why it is a problem.** A bug in the synthetic data module can degrade DSR erase response time. A slow governance scan can exhaust the asyncpg connection pool, making authentication fail. No isolation boundary between non-critical features and PDPL-critical paths.

**Recommended improvement.** Identify the three non-negotiable runtime paths (auth/token, DSR fulfilment, audit log write) and isolate them. Move CPU-bound work to background tasks or a separate worker process.

---

### 2.2 Infrastructure & On-Prem Constraints

#### Finding E: Production deployment has never run

**Observation.** `docker-compose.prod.yml` requires `NODE1_IP`–`NODE4_IP` for a 4-node MinIO EC:2 cluster. "Deploy to 4 Nutanix VMs" is listed as **not started** in the backlog. The DR smoke test runs `docker-compose.virtual-cluster.yml` — a single-machine simulation.

**Impact if ignored.** When a real production deployment is attempted, the operational complexity of transitioning from single-node to 4-node MinIO EC:2 will surface issues that only appear under real hardware.

**Recommended improvement.** The 4-node deployment must be executed and documented before any regulated data lands on the platform.

---

#### Finding F: Host-volume path is machine-specific and undocumented

**Observation.** `docker-compose.yml` hardcodes `volumes: - /mnt/bigdata/minio-data:/data`. A fresh clone on a machine without this path fails silently.

**Recommended improvement.** Replace with `${MINIO_DATA_PATH:-./data/minio}`. Document in `.env.example`. Fail loudly in `make init` if path is non-default and doesn't exist.

---

#### Finding G: Trino and Spark ports exposed without authentication gateway

**Observation.** Trino exposed on host port 8081/8088/8090. Spark Master RPC on 7077. MinIO metrics use `MINIO_PROMETHEUS_AUTH_TYPE: public`. Trino default password is `dev-trino-2024` unless `TRINO_ADMIN_PASSWORD` is explicitly overridden.

**Recommended improvement.** Remove `ports:` from `trino:` in base compose. Force all access through the FastAPI proxy. Convert `TRINO_ADMIN_PASSWORD` to `:?` required var.

---

### 2.3 Data Engineering Practices

#### Finding H: Schema divergence between platform_tables.schema_json and Iceberg catalog

**Observation.** Two truths exist for every table's schema: what `schema_json` in Postgres says, and what Iceberg's metadata in MinIO says. CDC connector schema evolution via Debezium bypasses the FastAPI `POST /tables/{id}/columns` endpoint entirely, silently diverging the two sources.

**Recommended improvement.** Add a `GET /tables/{id}/schema-sync-check` endpoint and daily DAG that compares `schema_json` against `SHOW COLUMNS FROM iceberg.warehouse.<t>` and creates a DQ issue on divergence.

---

#### Finding I: Rollback downstream-consumer guard is force-bypassable

**Observation.** `force=true` on rollback bypasses the downstream consumer check. Lineage is only recorded if operations go through FastAPI — Spark DAGs are invisible to the guard since the OpenLineage JAR is blocked.

**Recommended improvement.** Add `table.rollback.force` permission not in the standard admin bundle. Fix the OpenLineage JAR dependency.

---

#### Finding J: Classification scan has no resource governance

**Observation.** The daily admin sweep fires unlimited concurrent Trino queries with no concurrency limit, no table-size awareness, and no query budget.

**Recommended improvement.** Add `max_concurrent_scans` (default 3), per-table timeout, and per-run table budget. Use asyncio.Semaphore.

---

### 2.4 Governance & Metadata

#### Finding K: NDMO L5 self-certification is structurally circular

**Observation.** `ndmo_evidence.py` determines maturity levels by querying its own tables (counts of DQ rules, classification policies, RoPA records). An NDMO auditor would ask for operational evidence: DSR processed end-to-end, breach notification delivered within 72h, DQ issues escalated and closed.

**Impact if ignored.** A serious NDMO audit question — "show me a DSR you processed end-to-end" — would expose the gap between having a governance system and operating one.

**Recommended improvement.** Add operational signal metrics: DSR completion rate within SLA, DQ issue mean time to close, breach notification delivery confirmation rate. Add steward attestation endpoint for L5 claims.

---

#### Finding L: Lineage is application-layer inferred, not engine-proven

**Observation.** OpenLineage Spark JAR returns 404 (blocked). Direct Trino queries don't auto-emit lineage. Column-level lineage is an open backlog item.

**Recommended improvement.** Fix the OpenLineage JAR. Enable Trino's native OpenLineage event listener (available in Trino 432).

---

### 2.5 Security & Compliance

#### Finding M: HS256 symmetric JWT with a single key and no rotation path

**Observation.** `auth.py` uses `ALGORITHM = "HS256"` with a single `JWT_SECRET_KEY`. No graceful rotation mechanism exists. Rotating the key invalidates all active sessions simultaneously — including all DAGs hitting the API.

**Recommended improvement.** Switch to RS256. Store private key in Vault. Expose `/.well-known/jwks.json`. Add `kid` claim. Enable dual-key rotation.

---

#### Finding N: No brute force protection on /auth/token

**Observation.** No rate limiting, no account lockout, no IP-based throttling on the auth endpoint. The single `admin` user with full privileges is the highest-value target.

**Recommended improvement.** Add per-IP + per-username rate limit (10 attempts/minute). Log failed attempts with source IP. Alert on >5 failures in 60 seconds.

---

#### Finding O: MD5 PostgreSQL authentication is a security regression

**Observation.** `POSTGRES_HOST_AUTH_METHOD: md5` — a deliberate downgrade from PostgreSQL 15's default SCRAM-SHA-256 for Hive JDBC compatibility.

**Recommended improvement.** Scope MD5 only to the `hive` user via `pg_hba.conf`. Require SCRAM-SHA-256 for all other connections.

---

#### Finding P: Breach notification has no delivery guarantee

**Observation.** A fire-and-forget HMAC-signed webhook POST. If the URL is unreachable at breach creation time, the PDPL 72-hour notification obligation is silently missed.

**Recommended improvement.** Persistent delivery queue with retries, backoff, and Prometheus alert on delivery failure.

---

### 2.6 DevOps & Maintainability

#### Finding Q: Every API code change requires a container rebuild

**Observation.** FastAPI source is baked into the image. `docker restart` reuses the old image. No `/version` endpoint to verify which code is running.

**Recommended improvement.** Add `GET /api-info` returning `git_sha` and `image_build_timestamp`. Embed git SHA at image build time via `ARG GIT_SHA`.

---

#### Finding R: 15 Docker Compose files with no validation matrix

**Observation.** A change to the base compose can break any of the 14 overlay files silently. GitHub CI is permanently disabled.

**Recommended improvement.** Add `make validate-compose` target that runs `docker compose config --quiet` for each overlay. Re-enable self-hosted CI.

---

### 2.7 Cost & Operational Sustainability

#### Finding S: Feature scope is unsustainable for a small data team

**Observation.** Single deployment includes Trino, Spark, Airflow, Superset, Grafana, MinIO, 14 NDMO modules, privacy/DSR, CDC, RMD, MLflow (backlog), Feature Store (backlog), Vault, OPA, OIDC, TOTP, WebAuthn, synthetic data, sovereign RAG, agentic ops, carbon FinOps.

**Recommended improvement.** Publish a "minimum viable operations" runbook covering 5 most common failure modes with precise recovery steps. Reduce operational surface to services actually in use.

---

## 3. Hidden Assumptions Detected

1. **"All data access goes through the FastAPI control plane."** False for direct Trino JDBC, Superset SQL Lab, Spark DAGs writing to MinIO, and any operator connecting to exposed Trino port.
2. **"NDMO self-assessment score will satisfy a third-party auditor."** Based on artifact counts, not operational evidence.
3. **"Dev environment represents the production deployment."** All development is on Windows. Production is Linux VMs with different mount paths, network topology, hardware.
4. **"DR is validated because the virtual cluster smoke test passed."** Single-machine simulation ≠ real multi-node failure.
5. **"Silent exception swallowing in `_ensure_schema` is safe because DDL is idempotent."** Order-dependent migrations that are silently skipped leave the schema in an undefined state.
6. **"Classification scan identifies all sensitive data."** Samples only 1000 rows — PII appearing in row 1001+ is missed.
7. **"A daily DAG is sufficient for NDMO compliance evidence."** 72-hour breach and 30-day DSR obligations require near-real-time response, not daily batch.

---

## 4. Stress Test Thought Experiments

**Scenario 1: PostgreSQL goes down for 6 hours.**
Hive → Trino queries fail. Airflow → DAGs enter zombie state. FastAPI → audit log writes fail → possible total 500. Superset → dashboards fail. Keycloak → new logins fail. Recovery requires ordered restart and schema integrity verification.

**Scenario 2: MinIO data volume reaches 95% capacity.**
Spark writes fail at multipart commit (after compute runs). Iceberg snapshots corrupt. `remove_orphan_files` can't run. DQ DAG fails. Classification DAG fails. Audit logs stop writing. No Prometheus alert fires (rule not present).

**Scenario 3: JWT secret key leaked via committed .env.**
Attacker forges tokens with `roles: ["admin"]` + `privacy.unmask: true`. Downloads all tables via `/tables/{id}/export`. Rotates key → all active sessions invalidated simultaneously. All 17+ DAGs fail. Time to recovery: 30-60 minutes. Time for attacker to exfiltrate: less.

**Scenario 4: `DELETE /tables/{id}/rows` with an empty predicate on 9,999-row table.**
Row-delete cap is 10,000 rows. Delete succeeds — all data gone. Iceberg snapshot preserves prior state but operator must know this and act before `expire_snapshots` runs.

**Scenario 5: CDC connector receives schema change on source table.**
Debezium evolves Iceberg schema via Kafka Connect. `schema_json` in Postgres is not updated. NOT NULL / UNIQUE constraints now reference a column definition that no longer matches the actual table. API accepts or rejects inserts incorrectly.

---

## 5. Maturity Scores

| Domain | Score | Justification |
|--------|-------|---------------|
| Architecture & Design | **2/5** | Good layer separation and Iceberg foundation. Single PG SPOF, API-trust-only security, no migration tooling, monolithic control plane expansion. |
| Infrastructure & On-Prem | **2/5** | MinIO single-node in practice. Production multi-node never deployed. Host volume path breaks portability. DR is simulated. Trino/Spark ports exposed. |
| Data Engineering | **3/5** | Solid: Iceberg v2, S3A magic committer, schedule de-thundering, CDC with schema evolution. Weak: schema divergence risk, unbounded classification scans, UDF model session-scoped not catalog-persisted. |
| Governance & Metadata | **3/5** | Broad coverage across 14 modules. Partially operational. Fails on: circular self-certification, incomplete lineage, stewardship as label not capability boundary. |
| Security & Compliance | **2/5** | Symmetric HS256 JWT, no brute force protection, MD5 PG auth, public MinIO metrics, API-trust RLS, fire-and-forget breach notification, unconditional admin API key. |
| DevOps & Maintainability | **2/5** | No CI. Rebuild-to-deploy. 15 compose files with no validation. No schema versioning. No running-version endpoint. Knowledge concentration. |
| Cost & Operational Sustainability | **2/5** | Feature scope far exceeds small team capacity. SLOs declared but unmeasured. MTTD/MTTR not instrumented. Bus factor ~1. |

**Overall: 2.3/5**

---

## 6. Prioritized Improvement Roadmap

### Immediate (0–3 months)

| # | Action | Finding |
|---|--------|---------|
| I-1 | Remove Trino/Spark host port exposure; enforce required passwords | G, M |
| I-2 | Add persistent breach notification delivery queue | P |
| I-3 | Add MinIO disk-usage Prometheus alert rule (>85%) | Scenario 2 |
| I-4 | Add `/api-info` endpoint with `git_sha` + `build_timestamp` | Q |
| I-5 | Add brute force rate limiting on `/auth/token` | N |
| I-6 | Fix `MINIO_DATA_PATH` hardcoded host volume path | F |

### Medium Term (3–12 months)

| # | Action | Finding |
|---|--------|---------|
| M-1 | Migrate schema management to Alembic | C |
| M-2 | Switch JWT from HS256 to RS256 with JWKS endpoint | M |
| M-3 | Replace NDMO self-assessment artifact counts with operational signals | K |
| M-4 | Fix OpenLineage Spark JAR; enable Trino event listener | L, I |
| M-5 | Add schema-sync-check endpoint + divergence detection DAG | H |
| M-6 | Add classification scan resource governance | J |
| M-7 | Harden rollback downstream-consumer guard | I |
| M-8 | Add compose validation matrix Makefile target | R |
| M-9 | PostgreSQL MD5 → SCRAM-SHA-256 for non-Hive users | O |
| M-10 | Publish minimum viable operations runbook | S |

### Structural Redesign (if scaling/multi-tenant requirements emerge)

1. Decouple FastAPI monolith into bounded services (auth/audit, privacy/compliance, governance/metadata, query/catalog).
2. Implement Trino OPA connector for zero-trust policy enforcement at the query engine layer.
3. Introduce Trino resource groups and DAG-level query budgets for production load governance.
4. Separate PostgreSQL by workload with independent replicas.

---

*This audit reflects the state of the codebase as of main branch @ ef67a47 (2026-05-09). Findings are based on direct inspection of source files, compose configuration, migration code, auth logic, and operational runbooks.*
