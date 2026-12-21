# UrjaNex-AI Documentation Wiki

**Predict. Optimize. Empower.**

Welcome to the official engineering wiki for **UrjaNex-AI** — an enterprise AI-powered smart energy management, electricity bill prediction, anomaly triage, and DISCOM grid intelligence platform built with full support for the **Odisha Energy Innovation Hackathon 2027 (Problem S2: Smart Meter Data Analytics for Consumer Insights)**.

> [!NOTE]
> Launch **[UrjaNex AI — Intelligence for Every Watt (Vercel App)](https://urjanex-ai.vercel.app/)**, explore the **[Docs Website](https://ranjeet7680.github.io/UrjaNex-AI/)**, browse all **25 technical Wiki pages** via the right-hand sidebar, or inspect **[GHCR Container Packages](https://github.com/users/Ranjeet7680/packages?repo_name=UrjaNex-AI)**.

---

## Quick Benchmark Highlights (S2 Held-Out Validation — 6,207,289 Rows)

| Model | WAPE | MAE (kWh) | RMSE (kWh) | Peak-Hour WAPE | Improvement vs Official Baseline |
|---|---:|---:|---:|---:|---:|
| Official 28-Day Lag Baseline | `0.37759` | `0.19093` | `0.43949` | `0.34416` | — |
| 7-Day Seasonal Baseline | `0.36655` | `0.18535` | `0.43382` | `0.32210` | `+2.92%` |
| Historical Meter-Wise Interval Avg | `0.31306` | `0.15830` | `0.34026` | `0.27969` | `+17.09%` |
| XGBoost Forecaster (L1) | `0.30606` | `0.15476` | `0.34942` | `0.27592` | `+18.94%` |
| LightGBM Forecaster (L1) | `0.30385` | `0.15364` | `0.35002` | `0.27434` | `+19.53%` |
| **Weighted Ensemble (`0.50 / 0.20 / 0.30`)** | **`0.29950`** | **`0.15144`** | **`0.33980`** | **`0.26893`** | **`+20.68%`** |

---

## 25-Section Wiki Directory

### Platform & Architecture
1. [01. Overview & Product Vision](01-Overview-and-Vision)
2. [02. System & Cloud Architecture](02-System-and-Cloud-Architecture)
3. [03. Technology Stack](03-Technology-Stack)
4. [04. Design System & UI Architecture](04-Design-System-and-UI-Architecture)
5. [05. Landing Page & Interactive Calculators](05-Landing-Page-and-Interactive-Widgets)

### Core Platform Capabilities
6. [06. Authentication, Firebase & 7-Role RBAC](06-Authentication-Firebase-and-RBAC)
7. [07. Consumer Dashboard & Mobile PWA](07-Consumer-Dashboard-and-Mobile-PWA)
8. [08. Smart Meter Management & MQTT Ingestion](08-Smart-Meter-Management-and-MQTT)
9. [09. Deterministic Indian DISCOM Tariff Engine](09-Deterministic-DISCOM-Tariff-Engine)
10. [10. AI Electricity Bill Prediction & SHAP](10-AI-Bill-Prediction-and-SHAP)
11. [11. Demand Forecasting & Baselines](11-Demand-Forecasting-and-Baselines)
12. [12. Anomaly Detection & Human-Review Workflow](12-Anomaly-Detection-and-Incident-Workflow)
13. [13. DISCOM Enterprise Operations Center](13-DISCOM-Enterprise-Operations-Center)
14. [14. Energy Optimization & Carbon Intelligence](14-Energy-Optimization-and-Carbon-Intelligence)
15. [15. Urja AI Multi-Agent Orchestrator](15-Urja-AI-Multi-Agent-Orchestrator)

### Odisha Hackathon S2, API & DevOps
16. [16. Hackathon S2 Dataset & Schema Architecture](16-Hackathon-S2-Dataset-and-Schema)
17. [17. S2 Feature Engineering & WAPE Evaluation](17-S2-Feature-Engineering-and-WAPE-Evaluation)
18. [18. Official October 2026 Prediction Pipeline](18-Official-October-2026-Prediction-Pipeline)
19. [19. Backend REST, WebSocket & SSE Reference](19-Backend-API-and-Realtime-Reference)
20. [20. Security, NDA Compliance & Cloud Deployment](20-Security-NDA-Compliance-and-Cloud-Deployment)

### Guides, Voice AI & Operations (Extra Pages)
21. [21. Troubleshooting & FAQ](21-Troubleshooting-and-FAQ)
22. [22. Testing & CI/CD Guide](22-Testing-and-CI-CD-Guide)
23. [23. Container Registry & Docker Guide](23-Container-Registry-and-Docker-Guide)
24. [24. Voice AI & Multilingual Setup](24-Voice-AI-Multilingual-Setup)
25. [25. Contributing, Changelog & Roadmap](25-Contributing-Changelog-and-Roadmap)
