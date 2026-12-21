# 02. System & Cloud Architecture

UrjaNex follows a modular, decoupled five-layer architecture supporting local rapid development (SQLite + in-memory cache fallback + WebSocket telemetry simulator) as well as Google Cloud production deployment.

---

## End-to-End Architecture Flow

```text
Smart Meters / AMI / S2 Parquet Feeds
   │  (Eclipse Mosquitto MQTT / Authorized Utility REST / Manifest Loader)
   ▼
Ingestion & Stream Layer
   │  (Google Cloud Pub/Sub · DuckDB / PyArrow / Polars ETL)
   ▼
Storage & Feature Layer
   │  (PostgreSQL + TimescaleDB · Redis Cache · BigQuery Analytics · Cloud Storage)
   ▼
AI / ML & Agentic Intelligence Layer
   │  (LightGBM · XGBoost · Isolation Forest · SHAP · Deterministic Tariff Engine · Urja AI Orchestrator)
   ▼
FastAPI Gateway & Presentation Layer
   │  (REST /api/* · WebSocket /ws/telemetry · SSE /api/assistant/stream · React 19 Desktop & Mobile PWA)
```

---

## Repository Structure

| Directory | Purpose |
|---|---|
| `frontend/` | React 19 + TypeScript + Vite SPA/PWA, ECharts visualizations, Three.js 3D scenes, Firebase Web Auth |
| `backend/app/api/` | FastAPI routers (`auth.py`, `meters.py`, `discom.py`, `assistant.py`, `hackathon.py`) |
| `backend/app/ml/` | Core ML engines (`tariff_engine.py`, `bill_predictor.py`, `demand_forecaster.py`, `anomaly_detector.py`, `optimizer.py`) |
| `backend/app/hackathon/` | Problem S2 pipeline (`dataset_loader.py`, `schema_validator.py`, `data_preprocessor.py`, `exploratory_analysis.py`, `feature_engineering.py`, `demand_forecasting.py`, `bill_prediction.py`, `anomaly_detection.py`, `model_evaluation.py`, `model_registry.py`, `inference_service.py`) |
| `backend/app/agents/` | Multi-agent `UrjaNexAgentOrchestrator` with prompt-injection guardrails and tool calling |
| `backend/app/services/` | Seed data generator, ReportLab PDF/CSV reporting (`report_service.py`), WebSocket meter simulator (`simulator_service.py`) |
| `backend/scripts/` | Reproducible official S2 prediction generator (`generate_s2_predictions.py`) |
| `infrastructure/` | Eclipse Mosquitto MQTT configuration (`mosquitto/mosquitto.conf`) and Terraform GCP stack (`terraform/main.tf`) |
| `.github/workflows/` | Automated backend pytest & frontend lint/build CI/CD pipeline (`ci-cd.yml`) |

---

## Key Architectural Principles

1. **Deterministic Billing Separation:** ML models only predict `kWh` consumption; final INR bills are always computed deterministically by `tariff_engine.py`.
2. **IoT Gateway Modernization:** Uses authorized MQTT (`Eclipse Mosquitto` / `infrastructure/mosquitto/mosquitto.conf`) and utility REST APIs rather than discontinued Google Cloud IoT Core.
3. **Human-in-the-Loop Safety:** Anomaly alerts never auto-label electricity theft, and DISCOM operators must explicitly approve grid/maintenance actions (`POST /api/discom/approvals/{request_id}/decide`).
