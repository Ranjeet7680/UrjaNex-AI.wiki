# 15. Urja AI Multi-Agent Orchestrator

**Urja AI** (`backend/app/agents/orchestrator.py` and `frontend/src/components/assistant/UrjaAIAssistant.tsx`) is a floating multilingual chat and voice assistant backed by a Google ADK-aligned multi-agent router and Gemini (`gemini-2.5-flash` configurable via `GEMINI_API_KEY`).

---

## Nine Specialized Domain Agents

`UrjaNexAgentOrchestrator` routes every user prompt by intent and server-side RBAC permissions:

1. **Master Energy Intelligence Agent** — Intent routing, session state, safety checks, fallback handling
2. **Bill Prediction Agent** — Calls `predict_monthly_bill` and explains slab crossings & SHAP factors
3. **Energy Optimization Agent** — Calls `build_optimization_insights` for INR-quantified savings advice
4. **Anomaly Investigation Agent** — Summarizes flagged `AnomalyIncident` records & next inspection steps
5. **Demand Forecasting Agent** — Calls `generate_demand_forecast` & S2 model evaluation metrics
6. **DISCOM Operations Agent** — Restricted to `DISCOM_ROLES`; retrieves `GridAsset` and outage telemetry
7. **Carbon Intelligence Agent** — Computes emissions via configurable CEA India grid factors
8. **Customer Support Agent** — Grounded on verified `PLATFORM_KNOWLEDGE_BASE` documentation
9. **Report Generation Agent** — Produces structured CSV and ReportLab PDF exports (`/api/reports/meter/{meter_id}/csv|pdf`)

---

## Grounding, Guardrails & Audit Logging

- **Tool-Grounded Answers:** Agents must query actual SQLAlchemy meter readings, tariff rules, and S2 evaluation JSON (`hackathon/evaluation`) rather than fabricating numbers.
- **Prompt Injection Defense (`detect_prompt_injection`):** Rejects malicious attempts to bypass RBAC, leak secrets/manifest URLs, drop tables, or issue unauthorized meter disconnects.
- **Execution Traces:** Logs agent selection, tool calls, latency, and conversation history in `AgentConversation` and `AgentExecutionLog`.

---

## 13+ Language Support & Voice UX (`SUPPORTED_LANGUAGES`)

Supports **English** (`en-IN`) plus **12 Indian languages** (**Hindi, Bengali, Tamil, Telugu, Marathi, Gujarati, Kannada, Malayalam, Punjabi, Odia, Assamese, Urdu**), featuring:
- SSE token streaming (`POST /api/assistant/stream`)
- Animated voice waveform, explicit browser microphone permission request, Web Speech STT/TTS synthesis
- Suggested quick prompts (e.g., *"Why is my electricity bill increasing?"*, *"How can I save ₹500 per month?"*)
