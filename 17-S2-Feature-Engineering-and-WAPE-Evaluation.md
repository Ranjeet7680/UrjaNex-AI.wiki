# 17. S2 Feature Engineering & WAPE Evaluation

The core Problem S2 forecasting pipeline (`feature_engineering.py`, `demand_forecasting.py`, `model_evaluation.py`) predicts 15-minute `Int-kWh-I` (`pred_kwh_import`) with zero data leakage and strict temporal alignment.

---

## Leak-Free Feature Engineering (`build_leak_free_s2_features`)

- **Naive IST Calendar Alignment:** Strips timezone ambiguity cleanly and assigns every interval to its starting month (`INTERVAL_END_TIME - 1 second`).
- **Temporal Isolation:**
  - `train/` (`2025-09` to `2026-07`) trains models using surrogate CV slices computed strictly from pre-`2026-06-01` history.
  - `val/` (`2026-08` to `2026-09`, `6,207,289` rows) is forecasted strictly from `<= 2026-07-31 24:00:00` history.
  - October `test/` target consumption is completely unavailable; **zero future/same-month target lags are ever leaked**.
- **Engineered Features:**
  - Meter identifier (`METER_CODE` encoding), hour of day, quarter-hour slot (`0–95`), day of week, weekend flag, starting month
  - Multi-horizon historical lags: **96-interval (1 day)**, **672-interval (7 days)**, **2,688-interval (28 days)**
  - Historical meter-wise interval mean & standard deviation, rolling variability, outage frequency (`meter_power_fail_events`), event frequency (`meter_events`), and tariff category

---

## L1 Optimization & Held-Out Benchmark (`6,207,289` Rows)

Because **WAPE** (`sum(|actual - predicted|) / sum(|actual|)`) weights absolute error proportionally across meters, LightGBM (`regression_l1`) and XGBoost (`reg:absoluteerror`) are trained with L1 loss rather than L2 MSE:

| Model | WAPE | MAE (kWh) | RMSE (kWh) | Peak-Hour WAPE | Gain vs Baseline |
|---|---:|---:|---:|---:|---:|
| Official 28-Day Lag Baseline | `0.37759` | `0.19093` | `0.43949` | `0.34416` | — |
| 7-Day Seasonal Baseline | `0.36655` | `0.18535` | `0.43382` | `0.32210` | `+2.92%` |
| Historical Meter-Wise Interval Avg | `0.31306` | `0.15830` | `0.34026` | `0.27969` | `+17.09%` |
| XGBoost Forecaster (L1) | `0.30606` | `0.15476` | `0.34942` | `0.27592` | `+18.94%` |
| LightGBM Forecaster (L1) | `0.30385` | `0.15364` | `0.35002` | `0.27434` | `+19.53%` |
| **Weighted Ensemble (`0.50 LGB + 0.20 XGB + 0.30 Hist`)** | **`0.29950`** | **`0.15144`** | **`0.33980`** | **`0.26893`** | **`+20.68%`** |

Additional S2 tracks also evaluate `consumer_billing.parquet` (XGBoost/Random Forest/LightGBM best WAPE **`0.3344`**) and anomaly benchmarks in `DataIntelligencePanel.tsx`.
