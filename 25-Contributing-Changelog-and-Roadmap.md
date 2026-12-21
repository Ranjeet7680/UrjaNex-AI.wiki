# 25. Contributing, Changelog & Roadmap

Guidelines for contributing safely to **UrjaNex-AI**, release history, and upcoming engineering milestones.

---

## Release History

### `v1.0.0` — Initial Full-Stack & Hackathon S2 Release
- Full-stack **React 19 + FastAPI** smart energy platform with dark/light UI, 3D Smart Grid/Meter scenes, and responsive mobile PWA
- **Odisha Energy Innovation Hackathon 2027 (Problem S2)** pipeline: `DuckDB`/`PyArrow`/`Polars` ingestion, Data Quality `97.16/100`, Weighted Ensemble WAPE **`0.29950`** (`+20.68%` over `0.37759` baseline across `6,207,289` rows), and `3,001,065`-row prediction generator
- Deterministic multi-state Indian DISCOM tariff engine + XGBoost/SHAP bill predictor + What-If simulator
- End-to-end multilingual Voice & Chat **Urja AI** across 13 Indian languages
- Published GitHub Container Registry images (`urjanex-ai-backend` & `urjanex-ai-frontend`) + 25-page engineering Wiki

---

## Code-Only Contribution & NDA Rules

1. **Never commit sensitive assets:** Double-check `git diff --cached --name-only` for `.env`, `*.parquet`, `*.joblib`, `backend/data/`, `backend/artifacts/`, or `*.db*` before pushing.
2. **Preserve safety boundaries:** Do not introduce auto-disconnect grid commands or classify unreviewed anomalies as confirmed theft.
3. **Run checks before opening PRs:**
   - Backend: `.venv\Scripts\python.exe -m pytest -v`
   - Frontend: `npm run lint && npm run build`

---

## Product Roadmap

| Phase | Milestone |
|---|---|
| **Phase 1 (Delivered)** | S2 leak-free ensemble (`0.29950` WAPE), deterministic tariff engine, consumer/DISCOM dashboards, Voice Urja AI, CI/CD + GHCR containers |
| **Phase 2** | Live utility MQTT/HES TLS certificate onboarding & automated feeder overload SMS/WhatsApp dispatch webhooks |
| **Phase 3** | Quantile probabilistic interval forecasting (`P10`/`P50`/`P90`) deployed on Google Cloud Run + Vertex AI |
| **Phase 4** | Edge microgrid & rooftop solar net-metering reconciliation modules |
