# ClickHouse, Grafana & FastAPI (`04_storage/`, `05_api_grafana/`)

## 1. ClickHouse OLAP Storage (`04_storage/`)
- **Image:** `clickhouse/clickhouse-server:26.8` (`TZ=UTC`, `4g` RAM limit, bound strictly to `127.0.0.1:8123`).
- **Least-Privilege RBAC:**
  - `noc_admin`: schema initialization, `EXCHANGE TABLES`, backup/restore.
  - `stream_writer`: writes to `cdr_clean_stream` and `stream_progress`.
  - `batch_writer`: writes to `cdr_clean_batch_stage`.
  - `grafana_reader` (`readonly=1`): read-only access to KPI, alert, and pipeline metric views only (raw event tables denied).
- **Backup & Restore:** Verified native ClickHouse backup/restore via `scripts/storage/manage.py backup` with SHA-256 verification and `exact_diff = 0`.

## 2. Grafana NOC Dashboards (`https://noc.netruners.ir`)
- **Image:** `grafana/grafana:13.3.1-ubuntu` (`1g` RAM, `GF_DATABASE_WAL=true`, query/transaction retries `5`/`10`).
- **Pinned Plugins (`GF_PLUGINS_PREINSTALL_SYNC`):**
  - `grafana-clickhouse-datasource@4.25.0`
  - `volkovlabs-echarts-panel@7.3.0` (Business Charts)
- **Provisioned Datasources:** `ClickHouse-Telecom` (`uid: ch-telecom`) and `Prometheus-NOC` (`uid: prometheus`).
- **8 Provisioned Dashboards:**
  1. `NOC Live Monitoring [Dev 10k] — CDR v1.7` (`cdr-noc-live-v2`)
  2. `NOC Live Monitoring [Standard 1M] — CDR v1.7` (`cdr-noc-live-standard-v2`)
  3. `Telecom Network Management [Dev 10k] — CDR v1.7` (`cdr-management-v2`, Business Charts)
  4. `Telecom Network Management [Standard 1M] — CDR v1.7` (`cdr-management-standard-v2`, Business Charts)
  5. `NOC Live — CDR v1.7` (`cdr-noc-live`, multi-dataset variable)
  6. `NOC Final — CDR v1.7` (`cdr-noc-final`, multi-dataset variable)
  7. `Pipeline Quality — CDR v1.7` (`cdr-pipeline-quality`)
  8. `Infrastructure & API Monitoring — Prometheus` (`cdr-infra-monitoring`)

## 3. FastAPI NOC REST API (`https://api.netruners.ir`)
- **Stack:** `fastapi==0.167.0`, `uvicorn==0.56.0`, `clickhouse-connect==1.14.0`, `prometheus-client==0.21.1` (non-root container, `127.0.0.1:8000`).
- **Endpoints:**
  - `GET /health` — ClickHouse connectivity check (`{"status":"ok","clickhouse":"ok"}`)
  - `GET /docs` — Interactive OpenAPI / Swagger UI
  - `GET /api/v1/kpis` — Filtered cell/region/time KPIs (`dataset`, `source`, `region_id`, `cell_id`, `start`, `end`) + weighted `region_summary`
  - `GET /api/v1/alerts` — Active firing alerts (`active_count`) and alert history
  - `GET /api/v1/pipeline-metrics` — Run audit metrics and stream progress marker
  - `GET /metrics` — Prometheus exposition format (internal `noc_net` only; blocked externally with HTTP `403` by Nginx)
