# 20. Security, NDA Compliance & Cloud Deployment

UrjaNex enforces strict security engineering, confidential dataset governance, and cloud-ready Infrastructure-as-Code.

---

## Application & API Security Controls

- **Password & Token Hygiene:** `PBKDF2-HMAC-SHA256` (200k iterations, unique salt), signed `HS256` JWTs with device session tracking, and optional `PyOTP` TOTP MFA.
- **Server-Side Tenant & Role Isolation:** Every consumer query validates meter ownership (`user_id`); DISCOM routes require `DISCOM_ROLES`.
- **AI & Prompt Safety:** Input sanitization and `detect_prompt_injection` guard against instruction overrides, unauthorized meter disconnect prompts, or secret disclosure.

---

## Hackathon NDA Data Security & Deletion Workflow

UrjaNex is committed to **code-only** source control for the Odisha Energy Innovation Hackathon 2027:
- **`.gitignore` Protections:** Excludes `backend/data/`, `backend/artifacts/`, `backend/cache/`, `*.parquet`, `*_predictions.parquet`, `*.joblib`, `*.pkl`, `*.lgb`, `*.xgb`, `.env`, `backend/.env`, `*.db`, `*.db-*`.
- **Secret Isolation:** `URJANEX_DATASET_MANIFEST_URL` lives solely in environment variables / Secret Manager and is never embedded in frontend bundles or commits.
- **Authorized NDA Purge (`DELETE /api/hackathon/nda-purge`):** Programmatically deletes cached dataset files, derived intermediate tables, and trained model artifacts when requested — ensuring full compliance ahead of the **January 31, 2027** deletion deadline.

---

## Docker, MQTT, Terraform & CI/CD

| Component | File | Purpose |
|---|---|---|
| **Local Multi-Service Stack** | `docker-compose.yml` | Runs Backend, Frontend, PostgreSQL/TimescaleDB, Redis, and Eclipse Mosquitto MQTT |
| **MQTT Broker Config** | `infrastructure/mosquitto/mosquitto.conf` | Authorized IoT telemetry broker replacing retired Google Cloud IoT Core |
| **GCP Infrastructure-as-Code** | `infrastructure/terraform/main.tf` | Provisions Cloud Run, Cloud SQL, Memorystore Redis, Pub/Sub, BigQuery, Cloud Storage, Secret Manager |
| **GitHub Actions CI/CD** | `.github/workflows/ci-cd.yml` | Automated backend `pytest` suite (`backend/tests/`) + frontend TypeScript/Vite build verification |
