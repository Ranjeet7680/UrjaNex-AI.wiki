# 18. Official October 2026 Prediction Pipeline

To satisfy Odisha Energy Innovation Hackathon 2027 Problem S2 reproducibility requirements, UrjaNex provides a standalone deterministic submission generator at `backend/scripts/generate_s2_predictions.py` backed by `inference_service.py` and `model_registry.py` (`urjanex-s2-v1.0`).

---

## Execution Command (Local Authorized Environment)

```bash
cd backend
.venv\Scripts\python.exe scripts/generate_s2_predictions.py --team-id URJANEX
```

Output file generated locally (excluded from Git via `.gitignore`):
```text
backend/artifacts/TEAMID_S2_predictions.parquet
```

---

## Prediction Output Schema & Integrity Assertions

| Check | Requirement | Enforcement |
|---|---|---|
| **Target Partition** | `statement_2/test/meter_load_survey/2026-10.parquet` | Read via DuckDB / PyArrow preserving exact key order |
| **Required Columns** | `METER_CODE`, `INTERVAL_END_TIME`, `pred_kwh_import` | Exact column naming & naive local IST timestamps |
| **Expected Row Count** | **`3,001,065` rows** | Verified against distinct test keys with zero missing or extra keys |
| **Uniqueness** | Zero duplicate `(METER_CODE, INTERVAL_END_TIME)` pairs | Deduplication & uniqueness assertion before write |
| **Value Validity** | Finite & non-negative floats (`np.isfinite(pred) & (pred >= 0)`) | Clamped `>= 0.0` with NaN/Inf rejection check |
| **Leakage Guard** | Features derived strictly from `<= 2026-09-30 24:00:00` (`train/ + val/`) | No October actual consumption accessed |

> [!CAUTION]
> Prediction Parquet files (`*_predictions.parquet`) and trained `.joblib` artifacts are strictly excluded from Git and only generated on demand for technical committee evaluation.
