# 12. Anomaly Detection & Human-Review Workflow

UrjaNex detects abnormal smart meter behavior (`backend/app/ml/anomaly_detector.py` and `backend/app/hackathon/anomaly_detection.py`) while enforcing strict governance against automated false accusations.

---

## Multi-Method Detection Pipeline (`detect_meter_anomalies`)

1. **Isolation Forest (`sklearn.ensemble.IsolationForest`):** Multivariate scoring across consumption (`kWh`), hour-of-day, voltage deviation, and rolling baseline residuals.
2. **Statistical Z-Score & Domain Rules:**
   - **Sudden Consumption Spikes** (`z > 3.0` above diurnal expectation)
   - **Unusual Nighttime Load** (`01:00–04:00` sustained high kW for non-industrial meters)
   - **Unexpected Zero Readings** (possible CT failure, relay trip, or outage)
   - **Missing Interval Gaps** (telemetry drop / offline concentrator)
   - **Voltage / Current Drift** (under-voltage `< 205V` or over-voltage `> 252V`)
3. **Autoencoder Reconstruction Error (`hackathon/anomaly_detection.py`):** Evaluates non-linear interval pattern deviations correlated against `meter_events` logs.

---

## Incident Lifecycle & Governance (`PATCH /api/anomalies/{incident_id}/workflow`)

Every detected anomaly enters a persisted four-stage workflow:

```text
Detected  ──►  Under Review  ──►  Investigating  ──►  Resolved
```

Each incident record stores:
- `severity` (`Low`, `Medium`, `High`, `Critical`)
- `timestamp`, `meter_id`, `expected_kwh`, `observed_kwh`, and `anomaly_score`
- `possible_explanations` (e.g., HVAC fault, inverter bypass, CT drift, meter clock sync issue)
- `recommended_actions` (e.g., inspect appliance timer, verify meter seal, cross-check `meter_power_fail_events`)
- `review_status` and operator audit notes

> [!IMPORTANT]
> **Anti-False-Accusation Policy:** UrjaNex never classifies an anomaly as "confirmed electricity theft" automatically, nor does it autonomously disconnect any consumer meter. Human investigation by an authorized operator is mandatory.
