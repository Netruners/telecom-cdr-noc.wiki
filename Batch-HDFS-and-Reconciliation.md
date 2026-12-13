# Batch, HDFS & Reconciliation (`03_batch_reconcile/`, `scripts/storage/`)

## 1. Official Batch & HDFS Execution Path
Batch execution is routed strictly through `make batch` → `scripts/infra/run_batch.sh` → `scripts/storage/manage.py batch` → `scripts/batch/run_batch_container.sh` → `03_batch_reconcile/compose.batch.yml`:
1. Verifies ClickHouse authenticated SQL readiness and loads dataset `cell_inventory.csv`.
2. Starts the containerized HDFS cluster (`03_batch_reconcile/compose.hdfs.yml`: `namenode` + `datanode` on `noc_net`), waits for Safe Mode OFF, and prepares `/cdr/silver`.
3. Runs Spark Batch (`03_batch_reconcile/batch/`): schema/semantic validation, quarantine reporting, deduplication, Silver Parquet output to `hdfs://namenode:9000/cdr/silver`, and ClickHouse JDBC load into `cdr_clean_batch_stage` (`batch_writer`).
4. Storage Orchestrator (`manage.py batch`) validates staged counts against the independent reference oracle (`scripts/storage/reference.py`), computes `kpi_cell_minute_batch`, and records immutable evidence under `evidence/<dataset>/<run_id>/`.

```bash
CDR_SILVER_ROOT=hdfs://namenode:9000/cdr/silver make batch DATASET=dev RUN_ID=prod-dev-batch-001
```

## 2. Atomic Reconciliation (`manage.py reconcile`)
`manage.py reconcile` compares Streaming (`v_kpi_stream`) against authoritative Batch (`kpi_cell_minute_batch`), swaps `kpi_cell_minute_final` atomically via ClickHouse `EXCHANGE TABLES`, and verifies `v_final_diff = 0`:

```bash
python3 scripts/storage/manage.py reconcile dev \
  --run-id prod-dev-reconcile-001 \
  --yes \
  --stream-summary evidence/dev/prod-dev-001/stream_summary.json
```

### Production Verification (`dev` on VPS)
```text
BATCH STORAGE INTEGRATION: SUCCESS
Batch published: 10000 events -> 400 KPI rows, [9474, 247, 279, 9721, 10000]
Final verified: diff=0, alert minutes=8, incidents=2; original Stream diff={'PENDING_WATERMARK': 120}.
```
