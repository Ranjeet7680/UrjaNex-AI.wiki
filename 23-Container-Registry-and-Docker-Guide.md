# 23. Container Registry & Docker Guide

Pre-built container images for UrjaNex AI are published automatically to **GitHub Container Registry (GHCR)** and linked directly to the repository at [Ranjeet7680 Packages](https://github.com/users/Ranjeet7680/packages?repo_name=UrjaNex-AI).

---

## Published GHCR Images

| Service | Registry Image | Tags | Exposed Port |
|---|---|---|---|
| **Backend API & ML** | `ghcr.io/ranjeet7680/urjanex-ai-backend` | `:latest`, `:v1.0.0` | `8000` |
| **Frontend Web / PWA** | `ghcr.io/ranjeet7680/urjanex-ai-frontend` | `:latest`, `:v1.0.0` | `80` |

### Pull & Run Containers Directly

```bash
docker pull ghcr.io/ranjeet7680/urjanex-ai-backend:latest
docker pull ghcr.io/ranjeet7680/urjanex-ai-frontend:latest

docker run -d --name urjanex-backend -p 8000:8000 ghcr.io/ranjeet7680/urjanex-ai-backend:latest
docker run -d --name urjanex-frontend -p 8080:80 ghcr.io/ranjeet7680/urjanex-ai-frontend:latest
```

---

## Full Local Multi-Service Stack (`docker-compose.yml`)

`docker-compose.yml` provisions the complete 5-container development topology:
1. **`postgres` (`timescale/timescaledb:latest-pg16`)** — Time-series + transactional relational database on port `5432` with health checks
2. **`redis` (`redis:7-alpine`)** — Low-latency response/session cache on port `6379`
3. **`mosquitto` (`eclipse-mosquitto:2`)** — Authorized MQTT smart meter gateway on ports `1883` and `9001` (`infrastructure/mosquitto/mosquitto.conf`)
4. **`backend` (`./backend`)** — FastAPI server connected to TimescaleDB, Redis & Mosquitto
5. **`frontend` (`./frontend`)** — Nginx-hosted React 19 production bundle

```bash
docker compose up --build
```
