# 13. DISCOM Enterprise Operations Center

Built for **DISCOM Operators**, **DISCOM Administrators**, and **Energy Analysts** (`backend/app/api/discom.py`, `frontend/src/pages/DiscomDashboard.tsx`), the DISCOM portal aggregates fleet-wide telemetry, billing trends, outage reports, and S2 asset groupings.

---

## Core Operational Modules (`GET /api/discom/overview`)

- **Network & Regional Overview:** Aggregates monitored smart meters, active load (`MW`), energy loss / AT&C variance, billing realization, and meter connectivity health.
- **Feeder & Transformer Groupings (`feeder_name`, `dt_name`):** Groups consumption, peak demand, and reliability events strictly by verified feeder names and distribution transformer (`dt_name`) labels from dataset metadata — never fabricating unverified GPS coordinates or synthetic transformer IDs.
- **Interactive Grid Asset Visualization:** Supports region filtering, feeder/transformer status cards, demand heatmap density, and drill-down incident inspection.
- **Outage Reporting & Power-Fail Analytics (`POST /api/discom/outages`):** Correlates feeder outages with smart meter `meter_power_fail_events` restore durations and logs field maintenance schedules.
- **Consumer Segmentation & Billing Trends:** Compares Residential, Commercial, and Industrial demand profiles and monthly slab revenue distributions.

---

## Operator Approval Queue (`POST /api/discom/approvals/{request_id}/decide`)

High-impact utility actions (such as peak demand response advisories, transformer load balancing dispatches, or field meter inspection orders) enter an explicit **Human Approval Queue**.
- Authorized operators can **Approve** or **Reject** requests with mandatory audit reasoning.
- AI agents and automated anomaly scanners can propose recommendations, but **zero autonomous meter disconnects or critical grid control actions** execute without operator sign-off.
