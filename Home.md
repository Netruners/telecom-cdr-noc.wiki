# Telecom CDR NOC — Real-Time & Batch Network Quality Monitoring

Welcome to the official **NetRunners** technical Wiki for the **Telecom CDR NOC** platform (Hamrah-e Aval Data Engineering Bootcamp — Project 1, Data Contract `v1.7`).

## Live Production Services
| Service | Production URL | Security / Access |
|---|---|---|
| **Grafana NOC Dashboards** | https://noc.netruners.ir | HTTPS (Let's Encrypt), Grafana RBAC (`admin` / `noc-viewer`), 8 provisioned dashboards |
| **FastAPI NOC REST API** | https://api.netruners.ir/docs | HTTPS, Read-only ClickHouse (`grafana_reader`), `/metrics` blocked externally (`403`) |
| **Prometheus Monitoring** | https://prom.netruners.ir | HTTPS + Nginx Basic Auth (`htpasswd`), scraping `node-exporter`, `cadvisor`, FastAPI |
| **Apache Airflow** | https://airflow.netruners.ir | HTTPS, `LocalExecutor` + isolated PostgreSQL 16, live `cdr_noc_audit_and_health` DAG |

## Monorepo Structure
| Directory | Service / Role |
|---|---|
| `01_ingestion/` | Kafka KRaft (`7.6.0`) & rate-controlled Python CDR Producer (`cell_id` partitioning) |
| `02_streaming/` | Spark Structured Streaming (`3.5.1`), closed-window buffer, pre-watermark audit, ClickHouse v1.7 sink |
| `03_batch_reconcile/` | Spark Batch pipeline, HDFS Silver layer (`compose.hdfs.yml`), ClickHouse staging sink |
| `04_storage/` | ClickHouse `26.8` DDL (`init.sql`), UTC config, RBAC roles, reference manifests |
| `05_api_grafana/` | FastAPI REST API, Grafana `13.3.1` provisioning/dashboards, Prometheus config, Nginx configs |
| `06_orchestration/` | Apache Airflow DAGs (`cdr_batch_reconcile_pipeline`, `cdr_noc_audit_and_health`) |
| `scripts/` | Categorized host launchers & tools (`storage/`, `infra/`, `batch/`, `hdfs/`) |
| `tests/` | Unified automated pytest suite (`streaming/`, `batch/`, `api/`, `orchestration/`) |
| `docs/` | Contracts, deployment guides, benchmarks, reliability policy, and RCA |

## Team NetRunners & Ownership
| Member | GitHub | Primary Ownership |
|---|---|---|
| **Nikan Mafakheri** *(Team Lead)* | `@nikanmafakheri` | Kafka Ingestion (`01_ingestion/`) & Spark Structured Streaming (`02_streaming/`) |
| **Mehrdad Saljoughi** | `@mehrdad-saljoughi` | ClickHouse `v1.7` Storage (`04_storage/`), Reconciliation (`manage.py`), Reference Oracle & Grafana Dashboards |
| **Seyed Ghasem (Amir) Masoudi** | `@amirsut07` | Spark Batch Processing, Quality Reporting & HDFS Silver Layer (`03_batch_reconcile/`) |
| **MohammadAmin Khademi** | `@amin-khademi` | Production VPS, Network/SSL/Nginx, Docker Monorepo, CI/CD, FastAPI REST API, Prometheus, Airflow & E2E Integration |
| **Amir Rafat** | `@amirrafat88-cloud` | API & Analytics Support |
