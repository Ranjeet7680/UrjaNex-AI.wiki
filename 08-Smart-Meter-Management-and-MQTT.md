# 08. Smart Meter Management & MQTT Ingestion

UrjaNex provides multi-meter onboarding, ingestion validation, live simulator telemetry, and standards-based IoT connectivity (`backend/app/api/meters.py`, `backend/app/services/simulator_service.py`).

---

## Meter Management Features

- **Register & Onboard Meters (`POST /api/meters`):** Supports meter ID (`METER_CODE`), serial/QR identifier, physical location, tariff category/state assignment, and multiple meters per tenant.
- **Bulk CSV & JSON Import (`POST /api/meters/{meter_id}/import`):**
  - Parses user-uploaded or utility-exported readings (`timestamp`, `kwh`, optional `voltage`, `current`, `power_factor`).
  - Automatically flags **duplicate timestamps** and **missing 15-minute / hourly intervals** before committing verified readings.
- **Health & Sync Tracking:** Tracks `last_sync_at`, connectivity state, offline buffering catch-up, and source tagging (`Demo Data` vs. `Verified Import`).

---

## Real-Time Simulator & WebSocket Broadcaster

During local demonstration and evaluation, `run_meter_simulator_loop` (`backend/app/services/simulator_service.py`) emits realistic diurnal load curves over WebSocket (`/ws/telemetry`):
- Every payload includes `"source_label": "Demo Data"` and `"protocol": "WebSocket/MQTT-Sim"` so simulated telemetry is never mistaken for live physical utility readings.
- Frontend listeners in `AppShell.tsx` / `ConsumerDashboard.tsx` update KPI tiles and the Live Energy Flow card smoothly in real time.

---

## Authorized MQTT Gateway (No Cloud IoT Core)

In production, UrjaNex connects AMI concentrators and utility gateways via **Eclipse Mosquitto** (`infrastructure/mosquitto/mosquitto.conf`) over TLS or authorized utility REST webhooks rather than the retired Google Cloud IoT Core service.
- `MQTT_BROKER_HOST` and `MQTT_BROKER_PORT` are configurable via `backend/app/core/config.py` and surfaced cleanly in `GET /health`.
