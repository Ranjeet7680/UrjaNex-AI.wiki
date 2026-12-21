# 21. Troubleshooting & FAQ

Quick solutions for common issues encountered during local setup, Voice AI usage, S2 dataset evaluation, and container deployments.

---

## Frequently Asked Questions

### 1. Why did `backend-tests` fail on a fresh checkout without `.env`?
- **Cause:** Raw Hackathon S2 Parquet data and `URJANEX_DATASET_MANIFEST_URL` are confidential and excluded from Git by design.
- **Fix:** Always install all dependencies from `backend/requirements.txt` (includes `python-dotenv`, `duckdb`, `pyarrow`, `polars`, `fsspec`, `lightgbm`). `backend/tests/test_hackathon_s2.py` automatically detects CI / no-manifest mode and validates endpoints safely without requiring confidential files.

### 2. Why is `python-multipart` needed on `/api/assistant/voice`?
- FastAPI `UploadFile` and `Form(...)` multipart fields require `python-multipart>=0.0.12`. Verify it is installed in your `.venv` if you see a 500 or startup `RuntimeError`.

### 3. Why does Voice-to-Text show a fallback message on some browsers?
- Chrome / Edge provide native `SpeechRecognition` (`webkitSpeechRecognition`) over HTTPS or `localhost`.
- If a browser or embedded webview lacks `SpeechRecognition`, Urja AI automatically falls back to uploading the captured `MediaRecorder` blob to `POST /api/assistant/voice`. Set `GEMINI_API_KEY` in `backend/.env` to enable server-side multimodal audio transcription; otherwise type your query directly in the input bar.

### 4. Does UrjaNex use deprecated Google Cloud IoT Core?
- **No.** UrjaNex uses **Eclipse Mosquitto MQTT** (`infrastructure/mosquitto/mosquitto.conf`) and authorized utility REST/WebSocket gateways.

### 5. Can an anomaly alert automatically classify electricity theft or disconnect a meter?
- **No.** Every anomaly enters a 4-stage human review queue (`Detected → Under Review → Investigating → Resolved`), and DISCOM actions require explicit operator approval (`POST /api/discom/approvals/{request_id}/decide`).

### 6. How do I reset demo SQLite state locally?
- Stop Uvicorn, remove `backend/urjanex.db*`, and restart Uvicorn — `seed_initial_data` cleanly re-provisions demo tariffs, meters, and sample telemetry.
