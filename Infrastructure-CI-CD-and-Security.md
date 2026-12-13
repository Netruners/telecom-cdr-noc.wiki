# Infrastructure, CI/CD & Security

## 1. Production VPS & Network Hardening
- **Server:** ParsPack EU (Frankfurt), `Ubuntu 22.04`, `4 vCPU`, `8 GB RAM`, `80 GB SSD`, `8 GB Swap`, `TZ=UTC`.
- **User Separation:** `root` for OS/Nginx/Certbot; `deploy` for Docker Compose and `/opt/telecom-cdr-noc`.
- **Firewall (`ufw`):** Only ports `22/tcp`, `80/tcp`, and `443/tcp` open externally. All container ports (`3000`, `8000`, `8080`, `8123`, `9090`, `9092`) bind strictly to `127.0.0.1`.
- **Fail-Closed Secrets:** `docker-compose.yml` requires explicit secrets in `.env` (`${VAR:?...}`), verified automatically in CI.

## 2. Subdomain Reverse Proxy & TLS (`05_api_grafana/nginx/`)
| Subdomain | Loopback Upstream | Protection |
|---|---|---|
| `https://noc.netruners.ir` | `127.0.0.1:3000` | Let's Encrypt TLS + Grafana RBAC + WebSocket `/api/live/` |
| `https://api.netruners.ir` | `127.0.0.1:8000` | Let's Encrypt TLS + Security Headers + `/metrics` returns `403` |
| `https://prom.netruners.ir` | `127.0.0.1:9090` | Let's Encrypt TLS + Nginx Basic Auth (`/etc/nginx/.htpasswd-prom`) |
| `https://airflow.netruners.ir` | `127.0.0.1:8080` | Let's Encrypt TLS + Airflow Auth + `ENABLE_PROXY_FIX=True` |

## 3. Observability & Orchestration
- **Prometheus (`#53`):** `prom/prometheus:v2.55.1` (`7d` retention) + `node-exporter` + `cadvisor`, scraping host, container, and FastAPI `/metrics`.
- **Apache Airflow (`#54`):** `apache/airflow:2.10.4-python3.11` (`LocalExecutor`) + isolated `postgres:16-alpine` under `profiles: ["airflow"]`.
  - Live DAG `cdr_noc_audit_and_health` executes 4 stages over `noc_net` in **4 seconds**: `check_clickhouse_health` → `audit_reconciliation_parity` (`v_final_diff == 0`) → `verify_noc_api_and_alerts` → `verify_observability_stack`.

## 4. CI/CD Pipelines (`.github/workflows/`)
- **CI (`ci.yml`):** Runs on every PR and push to `dev`/`main`:
  - Repo hygiene (blocks `.env`, `.gz`, `.parquet`)
  - Python `compileall` syntax check
  - Full `pytest` suite (`streaming`, `batch`, `api`, `grafana dashboards`, `airflow DAGs`) on Python 3.11 + Java 17
  - Fail-closed Docker Compose validation
- **CD (`deploy.yml`):** Triggers on `push` to `main`:
  - Syncs repo to `/opt/telecom-cdr-noc` via SSH (preserving `.env` and volumes)
  - Runs `scripts/infra/up.sh` (ClickHouse authenticated SQL ping, `manage.py init`, inventory load, ordered service startup)
  - Verifies Grafana and FastAPI `/health` endpoints
