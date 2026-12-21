# 10. AI Electricity Bill Prediction & SHAP

The Bill Prediction engine (`backend/app/ml/bill_predictor.py`) combines time-series consumption regression (`XGBRegressor`) with SHAP feature attribution (`_compute_shap_factors`) and feeds predicted cycle `kWh` into `calculate_deterministic_bill`.

---

## Prediction Pipeline (`predict_monthly_bill`)

1. **Daily Feature Matrix Construction:** Aggregates historical meter readings into daily consumption totals along with day-of-week, weekend indicator, rolling 7-day average, rolling standard deviation, and temperature/seasonal proxies.
2. **XGBoost Consumption Forecast:** Predicts remaining daily consumption through the end of the active billing cycle.
3. **Deterministic Tariff Projection:** Passes `(month_to_date_kwh + projected_remaining_kwh)` and `peak_kwh` through `calculate_deterministic_bill` to yield:
   - `projected_month_kwh` and `projected_bill_inr`
   - `90%` Confidence Interval (`lower_bill_inr`, `upper_bill_inr`, `confidence_score`)
   - Daily cumulative bill trajectory for chart visualization
   - Previous-cycle and budget variance metrics

---

## SHAP Explainability (`_compute_shap_factors`)

Rather than black-box predictions, `predict_monthly_bill` computes TreeSHAP / feature contributions explaining *why* a bill is rising or falling:
- **Evening Peak Cooling / Load Factor**
- **7-Day Rolling Consumption Momentum**
- **Weekend vs. Weekday Usage Shift**
- **Tariff Slab Crossing Impact** (e.g., entering a higher marginal `₹/kWh` tier)

---

## Interactive What-If Simulator (`POST /api/billing/what-if`)

Consumers can adjust simulated monthly `kWh`, peak-hour shift %, or tariff plan inside the **Bill Prediction** tab or Landing preview to instantly see:
- Exact recalculated slab-by-slab INR breakdown
- Marginal rupee savings from shifting load out of ToD peak hours or trimming slab overflow
- Budget compliance alerts
