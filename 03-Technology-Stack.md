# 03. Technology Stack

Every layer of UrjaNex is built with modern, production-grade tooling chosen for responsiveness, analytical throughput on multi-million-row smart meter datasets, and cloud portability.

---

## Frontend Stack (`frontend/package.json`)

| Category | Technology | Role in UrjaNex |
|---|---|---|
| Core UI | **React 19, TypeScript, Vite** | Fast client rendering, strict typing, code splitting |
| Styling & Motion | **Tailwind CSS v4, Motion for React** | Dark/light design tokens, glassmorphic cards, smooth transitions |
| Data Visualization | **Apache ECharts (`echarts`)** | High-density zoomable hourly/daily/S2 time-series charts, heatmaps, SHAP bars |
| 3D Graphics | **Three.js, React Three Fiber** | Interactive 3D Smart Grid (`SmartGridScene.tsx`) & 3D Smart Meter (`SmartMeter3D.tsx`) |
| State & Fetching | **TanStack Query, Zustand** | Server cache synchronization and auth/theme/language persistence (`useAppStore.ts`) |
| Auth & Icons | **Firebase Web SDK (`firebase`), Lucide React** | Google Sign-In (`elaborate-scope-312004`) and crisp technical iconography |
| Offline / Mobile | **PWA (`manifest.webmanifest`, `sw.js`)** | Installable mobile web experience with offline asset caching |

---

## Backend Stack (`backend/requirements.txt`)

| Category | Technology | Role in UrjaNex |
|---|---|---|
| Web Framework | **Python 3.12, FastAPI, Uvicorn** | Async REST endpoints, WebSocket `/ws/telemetry`, SSE `/api/assistant/stream` |
| Persistence & Cache | **SQLAlchemy, SQLite / PostgreSQL + TimescaleDB, Redis** | Relational/time-series storage; Redis caching with automatic in-memory fallback |
| Big Data / Parquet | **DuckDB, Polars, PyArrow, Pandas, NumPy** | Column-projected streaming over remote Parquet shards (`6M+` rows) |
| Reporting & Security | **ReportLab, PyJWT, PyOTP, PBKDF2** | Structured PDF/CSV downloads, JWT auth, TOTP MFA |

---

## AI, Machine Learning & Infrastructure

| Category | Technology | Role in UrjaNex |
|---|---|---|
| Forecasting & Tabular ML | **LightGBM, XGBoost, Scikit-learn** | L1 15-min S2 demand forecasting, bill regression, Random Forest benchmarks |
| Explainability & Anomaly | **SHAP, Isolation Forest, Autoencoder** | Feature attribution factors and unsupervised anomaly scoring |
| Agentic AI | **Google Gemini API + ADK-aligned Orchestrator** | Intent routing across 9 domain agents with fallback knowledge grounding |
| Cloud & DevOps | **Docker Compose, Terraform, GitHub Actions, Mosquitto MQTT** | Reproducible local stack + GCP Cloud Run, Cloud SQL, Pub/Sub, BigQuery |
