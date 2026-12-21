# 11. Demand Forecasting & Baselines

UrjaNex provides consumer-level and network-level demand forecasting (`backend/app/ml/demand_forecaster.py`, `GET /api/forecast/demand/{meter_id}`) across multiple horizons: **Hourly, Next 24 Hours, Next 7 Days, Monthly, and Seasonal**.

---

## Baseline Benchmarking Requirement

In line with sound time-series engineering, every ML demand forecast is continuously compared against a **Seasonal-Naive Baseline** (repeating equivalent hour/day consumption from the prior cycle/week) before promoting outputs:
- Computed metrics: **MAPE** (`_mape`), **RMSE** (`_rmse`), and **WAPE** (`compute_wape` in `hackathon/model_evaluation.py`).
- Prediction upper and lower uncertainty bands (`lower_kwh`, `upper_kwh`) accompany every horizon point so operators and consumers see forecast uncertainty clearly.

---

## Multi-Horizon Feature Inputs

| Horizon | Key Drivers Modeled |
|---|---|
| **Next 24 Hours (Hourly / 15-min)** | Diurnal load curve, hour-of-day, recent lag (`96` intervals), temperature/cooling profile |
| **Next 7 Days** | Day-of-week seasonality, weekend vs. weekday patterns, 7-day lag (`672` intervals) |
| **Monthly & Seasonal** | Long-horizon trend, 28-day lag (`2,688` intervals), holiday/festival effects, tariff category |

---

## Peak Demand Alerts & Capacity Context

- Automatically identifies top peak windows (typically `18:00–22:00` IST residential / `11:00–17:00` commercial) and triggers **Peak Demand Alerts** when forecasted load exceeds historical P90 thresholds.
- Capacity utilization percentages are rendered strictly where verified feeder/sanctioned capacity metadata exists.
