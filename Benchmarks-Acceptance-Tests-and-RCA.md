# Benchmarks, Acceptance Tests & RCA

## 1. Six Acceptance Tests Summary
| # | Acceptance Criterion | Verified Result |
|---|---|---|
| 1 | 1,000,000 `standard` rows & SHA-256 match `MANIFEST.json` | **PASS** — exact row count & SHA-256 verified (`#51`) |
| 2 | Isolated `quality_fixture.jsonl` (`1 valid, 1 dup, 3 rejected`) | **PASS** — verified in `telecom_fixture` & `tests/streaming/test_audit.py` |
| 3 | Detect both injected incidents (`CELL0002` & `CELL0004`) | **PASS** — `CELL0002` (`4` mins `>= 20%`, max `51.06%`) & `CELL0004` (`4` mins `>= 20%`, max `58%`) |
| 4 | Streaming vs Batch parity after Reconciliation (`v_final_diff = 0`) | **PASS** — Production VPS `dev`: `10,000` events, `400` KPIs, `v_final_diff = 0`, `incidents = 2` |
| 5 | Kill processor + Replay from `earliest` without double-counting | **PASS** — `10,000` deduped rows in `cdr_clean_stream FINAL`, `400` windows (`#48`) |
| 6 | Late-data injection & Watermark policy + Batch recovery | **PASS** — `tests/streaming/test_late_data.py` & `docs/reliability/watermark-and-backup-policy.md` (`#49`) |

## 2. Performance Benchmarks (`standard` — 1,000,000 Events)
- **Local Workstation (`dev-server`, i7-12650H / 16 GiB RAM — `docs/benchmark/local-1m-benchmark.md`):**
  - Kafka Producer: `225,683.6 rec/s`
  - Spark Structured Streaming: `55.66 s` (`17,967 events/s`, `20,000` windows, peak `2.361 GiB` RAM)
  - ClickHouse Storage Footprint: `401.1 MiB`
- **Production VPS (`195.248.241.53`, 4 vCPU / 8 GiB RAM):**
  - Kafka Producer (`prod-std-001`): `1,000,000` records in **`9.1 s` (`109,513.2 rec/s`)**
  - Steady-State Full Stack Footprint (ClickHouse + Grafana + Kafka + FastAPI + Prometheus + Exporters): **`1.67 GiB` RAM (`22%`)** & **`2%` CPU**
- **Format Comparison (`JSONL.gz` vs `Parquet` on 1M rows):**
  - `JSONL.gz`: `21 MB` on disk, `4.21 s` read time
  - `Parquet`: `15 MB` on disk (`-28.6%`), `0.20 s` read time (**`21×` faster**)

## 3. Controlled Fault RCA (`docs/ops/rca-and-network-table.md`)
Documented full `Symptom -> Log -> Root Cause -> Remediation -> Retest` traces for:
1. ClickHouse `grafana_reader` least-privilege raw-table access denial (`HTTP 403 / Code 497`)
2. Fail-closed Compose secret validation (`I-20`) preventing empty-password deploys on VPS
3. Grafana SQLite lock contention (`SQLITE_BUSY`) mitigated via `GF_DATABASE_WAL=true`, query/tx retries, and `1g` RAM (`#68`)
4. Committed-window live streaming publication fix (`02_streaming/streaming/committed.py`, `#68`)
