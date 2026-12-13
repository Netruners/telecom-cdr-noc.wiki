# Architecture & Data Contract (`v1.7`)

## End-to-End Architecture
```mermaid
flowchart LR
    RAW["Raw CDR Archive (JSONL.gz)"] --> PROD["01_ingestion: Python Producer"]
    PROD --> KAFKA["Kafka KRaft (4 partitions, key=cell_id)"]
    KAFKA --> STREAM["02_streaming: Spark Structured Streaming"]
    STREAM --> CH[("04_storage: ClickHouse 26.8")]

    RAW --> BATCH["03_batch_reconcile: Spark Batch"]
    BATCH --> HDFS[("HDFS Silver Parquet (/cdr/silver)")]
    BATCH --> CH
    CH --> RECON["manage.py reconcile (EXCHANGE TABLES)"]

    CH --> GRAFANA["Grafana 13.3.1 (noc.netruners.ir)"]
    CH --> API["FastAPI REST API (api.netruners.ir)"]
    API --> PROM["Prometheus + Exporters (prom.netruners.ir)"]
    PROM --> GRAFANA
    AIRFLOW["Apache Airflow (airflow.netruners.ir)"] --> CH
    AIRFLOW --> API
    AIRFLOW --> GRAFANA
    AIRFLOW --> PROM
```

## CDR Event Schema (`schema_version = 1`)
Each raw CDR record in `cdr.jsonl.gz` is intentionally out-of-order and validated against:
- `event_id` (non-empty string, deduplication key)
- `subscriber_id` (non-empty synthetic subscriber ID)
- `cell_id` (foreign key to active cell in `cell_inventory.csv`)
- `start_ts`, `end_ts` (UTC ISO-8601; `end_ts >= start_ts`; 1-minute tumbling window derived from `end_ts`)
- `outcome` (`COMPLETED` | `DROPPED` | `FAILED`)
- `schema_version` (`1`)

## KPI Definitions (ClickHouse `v1.7`)
All KPIs are computed at `(cell_id, window_start)` granularity in UTC, with region-level rollups weighted from numerators and denominators (never unweighted averages of percentages):

- `established_cnt = completed_cnt + dropped_cnt`
- `total_attempts = completed_cnt + dropped_cnt + failed_cnt`
- `drop_rate (%) = 100 * dropped_cnt / established_cnt` *(NULL / Unknown if denominator is 0)*
- `fail_rate (%) = 100 * failed_cnt / total_attempts` *(NULL / Unknown if denominator is 0)*

## Alerting Rule
A cell incident alert triggers when:
- `drop_rate > 20%`, AND
- `established_cnt >= 15`, AND
- Sustained across consecutive 1-minute UTC windows (`v_active_alerts` & `v_alert_history`).

## Dataset Isolation
Three strictly isolated ClickHouse databases prevent mixing test/dev/standard keys:
- `telecom_dev` — 10,000 events, 20 cells, 20 minutes (`2026-01-01 00:00`–`00:20 UTC`)
- `telecom_standard` — 1,000,000 events, 200 cells, 100 minutes (`2026-01-01 00:00`–`01:40 UTC`)
- `telecom_fixture` — Isolated quality fixture (`1` valid, `1` duplicate, `3` rejected)
