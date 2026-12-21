# 01. Overview & Product Vision

**UrjaNex** (*Predict. Optimize. Empower.*) is a full-stack smart energy intelligence platform designed to transform raw smart meter telemetry (AMI / 15-minute intervals) into accurate electricity bill forecasts, regional load predictions, anomaly triage workflows, and actionable energy savings.

---

## Core Mission

Electricity consumers and Indian distribution utilities (DISCOMs) face complementary challenges:
- **Consumers** experience unexpected monthly bill shocks due to complex tiered tariff slabs, Time-of-Day (ToD) surcharges, and seasonal cooling loads without clear forward visibility.
- **DISCOMs** manage millions of 15-minute interval meter streams, feeder-level load surges, power-failure diagnostics, and billing revenue variance that manual spreadsheets cannot scale to analyze.

UrjaNex unifies both perspectives on a single platform with strict tenant isolation and role-based access control.

---

## Stakeholder Matrix

| Stakeholder Group | Primary Capabilities in UrjaNex |
|---|---|
| **Residential, Commercial & Industrial Consumers** | Live/simulated consumption dashboards, slab-accurate bill prediction, What-If simulator, appliance/solar calculators, multilingual Urja AI assistant |
| **DISCOM Operators & Administrators** | Regional asset visualization, feeder-name & transformer-name (`dt_name`) groupings, outage logs, AT&C energy loss views, human-approved operational queue |
| **Energy Analysts & Data Scientists** | S2 Data Intelligence workspace, schema audits, missing-data/outlier analysis, LightGBM/XGBoost WAPE benchmarks, SHAP factor attributions |
| **Platform Administrators** | User & role governance across 7 RBAC roles, audit trails, NDA purge controls |

---

## Odisha Energy Innovation Hackathon 2027 Alignment

UrjaNex natively integrates **Problem Statement S2 — Smart Meter Data Analytics for Consumer Insights**:
- Forecasts 15-minute active energy import (`Int-kWh-I` → `pred_kwh_import`) across October 2026 (`3,001,065` intervals).
- Beats the official 28-day lag WAPE baseline (`0.37759` on validation) by **+20.68%** using a leak-free weighted ensemble (`0.29950` WAPE on `6,207,289` held-out validation rows).
- Extends S2 telemetry into consumer billing intelligence, event-correlated anomaly triage, and feeder/transformer analytics without leaking restricted raw utility records into Git or client bundles.
