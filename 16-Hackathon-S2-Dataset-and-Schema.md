# 16. Hackathon S2 Dataset & Schema Architecture

UrjaNex implements the **Odisha Energy Innovation Hackathon 2027 (Problem S2 — Smart Meter Data Analytics for Consumer Insights)** data architecture cleanly inside `backend/app/hackathon/`.

---

## Manifest-Driven Ingestion (`dataset_loader.py`)

`HackathonDatasetLoader` resolves Parquet shard URLs from `URJANEX_DATASET_MANIFEST_URL` (stored strictly in backend `.env` / Secret Manager, never committed or exposed to frontend code):
- Uses `requests`, `fsspec`, `PyArrow`, `DuckDB`, and `Polars` with **column projection**, **row-group filtering**, retry/timeout handling, and local SHA/size integrity checks.
- **Separate Table Loaders (Never Concatenates Disparate Schemas):**
  1. `meter_load_survey/` (`train/`, `val/`, `test/`) — 15-minute interval energy import (`Int-kWh-I`), export, voltage/current columns
  2. `meter_registers/` — Daily/monthly cumulative energy registers
  3. `meter_events/` — Smart meter tamper/diagnostic/event logs
  4. `meter_power_fail_events/` — Power outage start/restore durations
  5. `consumer_billing.parquet` — Monthly consumer billing history
  6. `reference/consumer_details.parquet` — Masked consumer/meter mapping, tariff category, `feeder_name`, `dt_name`

---

## Validation, Preprocessing & EDA

| Module | Responsibilities |
|---|---|
| `schema_validator.py` | Verifies expected column types, non-empty row counts, and table integrity (`validate_parquet_file`, `validate_dataset_integrity`) |
| `data_preprocessor.py` | Audits duplicates, missing 15-min intervals, naive IST timestamps, starting-month assignment (`INTERVAL_END_TIME - 1s`), unit checks, and outlier rates |
| `exploratory_analysis.py` | Computes dataset dimensions, missingness heatmap stats, diurnal/seasonal curves, feeder/transformer groupings, and an overall **Data Quality Score (`97.16 / 100`)** |

Fields marked `UNCONFIRMED` in `DATA_DICTIONARY.md` are never overloaded with assumed physical meanings.
