# Streaming & Ingestion (`01_ingestion/`, `02_streaming/`)

## 1. Kafka & Producer (`01_ingestion/`)
- **Broker:** Single-node Kafka KRaft (`confluentinc/cp-kafka:7.6.0`), `4` partitions, `RF=1`, `retention.ms=-1` for full replayability.
- **Producer (`01_ingestion/ingestion/producer.py`):**
  - Reads `.jsonl.gz` or `.jsonl` streams with configurable rate limiting (`--rate 0` for max throughput).
  - Partitions by `cell_id` key, handles `BufferError` backpressure, and forwards malformed lines cleanly so Spark handles quarantine uniformly.
  - Per-run topic isolation (`telecom.cdr.raw.<dataset>.<run_id>`) prevents cross-run contamination.

## 2. Spark Structured Streaming (`02_streaming/streaming/`)
- **Validation & Enrichment (`job.py`, `schema.py`):** Strict schema parsing, non-empty `subscriber_id`, `end_ts >= start_ts`, valid `outcome`, `schema_version == 1`, and active `cell_inventory.csv` broadcast join. Invalid records route to Quarantine.
- **Event-Time Watermark & Dedup:** `withWatermark("end_ts", "5 minutes")` + `dropDuplicatesWithinWatermark(["event_id"])` on UTC event time.
- **Closed-Window Live Publication (`buffer.py`, `committed.py`):**
  - Stages micro-batch rows in SQLite (`ClosedWindowBuffer`) and reads conservative watermarks from committed Spark checkpoints (`committed.py`).
  - Publishes only closed 1-minute windows (`window_end <= watermark`) live during execution with stable `publication_id` and configurable `demo` vs `performance` pacing.
- **Pre-Watermark Idempotent Audit (`audit.py`):**
  - Independent `cdr_audit` query maintains an idempotent per-`batch_id` SQLite ledger (`seen_events`, `batch_ledger`, `rejected_events`) so `valid`, `duplicate`, and `rejected` counts are exact and unaffected by watermark late-event drops.
- **Memory-Safe ClickHouse Sink (`sink.py`):**
  - Uses `toLocalIterator()` with 2,000-row chunked inserts (replacing `toPandas()`) into `cdr_clean_stream` (`ReplacingMergeTree`) and `stream_progress` via `stream_writer`.

## 3. Managed Run Lifecycle (`scripts/infra/stream_run.py`)
```bash
# Start a managed run (registers run_id, creates topic/checkpoint, produces, freezes broker offsets)
make stream DATASET=dev RUN_ID=prod-dev-001 PUBLICATION_MODE=demo WINDOW_PUBLISH_INTERVAL_SECONDS=10

# Verify frozen offsets committed on cdr_main & cdr_audit, drain closed windows, emit stream_summary.json
make finish-streaming DATASET=dev RUN_ID=prod-dev-001
```
