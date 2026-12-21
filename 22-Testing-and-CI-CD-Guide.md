# 22. Testing & CI/CD Guide

UrjaNex enforces automated testing across both Python backend services and React/TypeScript frontend bundles on every push and pull request via [`.github/workflows/ci-cd.yml`](https://github.com/Ranjeet7680/UrjaNex-AI/blob/main/.github/workflows/ci-cd.yml).

---

## Backend Automated Test Suite (`backend/tests/`)

| Test File | What It Verifies |
|---|---|
| `tests/test_hackathon_s2.py` | WAPE zero-denominator guard (`compute_wape`), secret-leak audit across `frontend/src/`, `/api/hackathon/status` & `/files` URL redaction, EDA/evaluation assertions when pipeline artifacts exist, and `DataIntelligenceAgent` routing |
| `tests/test_urjanex_api.py` | Deterministic multi-state Indian DISCOM slab math (`tariff_engine.py`), role-based tenant protection (`403` on consumer hitting `/api/discom/overview`), bill prediction + SHAP, demand forecast vs seasonal-naive baseline, prompt-injection blocking, `/api/assistant/voice` + `DELETE /api/assistant/history`, PDF/CSV exports, and DISCOM operator approval flow |

Run locally (including clean CI simulation without `.env`):

```powershell
cd backend
.venv\Scripts\python.exe -m pytest -v
```

---

## Frontend Typecheck & Production Build

```bash
cd frontend
npm run lint    # runs tsc --noEmit
npm run build   # runs tsc -b && vite build
```

---

## GitHub Actions Jobs (`.github/workflows/ci-cd.yml`)

1. **`backend-tests`** (`ubuntu-latest`, Python `3.12`): Installs `backend/requirements.txt` and runs `pytest -v`.
2. **`frontend-build`** (`ubuntu-latest`, Node `22`): Runs `npm ci`, `npm run lint`, and `npm run build`.
3. **`publish-packages`** (`needs: [backend-tests, frontend-build]`): Builds both Docker images and pushes tagged containers to GitHub Container Registry (`ghcr.io`).
