# 19. Backend REST, WebSocket & SSE Reference

All FastAPI routers mount under `API_PREFIX = "/api"` (`backend/app/main.py`) alongside `/health` and WebSocket `/ws/telemetry`.

---

## Endpoint Summary

### Authentication & Account (`/api/auth`)
- `GET /api/auth/roles` — Lists all 7 platform RBAC roles
- `POST /api/auth/register` · `POST /api/auth/login` · `POST /api/auth/demo-login` · `POST /api/auth/google`
- `POST /api/auth/otp/send` · `POST /api/auth/otp/verify` · `POST /api/auth/verify-email`
- `POST /api/auth/password-reset/request` · `POST /api/auth/password-reset/confirm`
- `GET /api/auth/me` · `PATCH /api/auth/profile` · `PATCH /api/auth/consent` · `DELETE /api/auth/account`
- `POST /api/auth/mfa/setup` · `enable` · `disable` · `GET /api/auth/sessions` · `POST /api/auth/sessions/{session_id}/revoke`

### Meters, Forecasting, Tariffs & Optimization (`/api`)
- `GET /api/tariffs` · `GET /api/meters` · `POST /api/meters` · `POST /api/meters/{meter_id}/import`
- `GET /api/dashboard/consumer/{meter_id}` — Full KPIs, granular charts, bill forecast, SHAP, carbon, insights
- `POST /api/billing/what-if` — Deterministic Indian DISCOM tariff what-if simulator
- `GET /api/forecast/demand/{meter_id}` — Multi-horizon forecast vs seasonal-naive baseline
- `POST /api/anomalies/{meter_id}/scan` · `PATCH /api/anomalies/{incident_id}/workflow`
- `POST /api/optimization/solar` — Solar sizing, bill savings & payback calculator

### DISCOM Enterprise Operations (`/api/discom`)
- `GET /api/discom/overview` — Regional meters, load, feeder/transformer groupings, anomalies, approval queue
- `POST /api/discom/approvals/{request_id}/decide` · `POST /api/discom/outages`

### Urja AI Assistant, Reports & Notifications (`/api`)
- `GET /api/public/live-stats` · `POST /api/public/contact`
- `GET /api/assistant/languages` · `POST /api/assistant/query` · `POST /api/assistant/stream` (SSE) · `GET /api/assistant/history`
- `GET /api/notifications` · `POST /api/notifications/{notification_id}/read` · `PUT /api/notifications/preferences`
- `GET /api/reports/meter/{meter_id}/csv` · `GET /api/reports/meter/{meter_id}/pdf`

### Hackathon S2 Data Intelligence (`/api/hackathon`)
- `GET /api/hackathon/status` · `/files` · `/schema` · `/data-dictionary` · `/eda` · `/evaluation` · `/meter/{meter_code}`
- `POST /api/hackathon/pipeline/run` · `DELETE /api/hackathon/nda-purge`

### Realtime & Health
- `GET /health` — Reports DB/cache backend (`Redis` or in-memory fallback), Gemini status, MQTT config
- `WS /ws/telemetry` — Live simulated smart meter telemetry stream (`source_label: "Demo Data"`)
