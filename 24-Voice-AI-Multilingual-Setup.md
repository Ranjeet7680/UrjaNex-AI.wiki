# 24. Voice AI & Multilingual Setup

Urja AI (`frontend/src/components/assistant/UrjaAIAssistant.tsx`, `backend/app/api/assistant.py`) delivers end-to-end voice input, real-time audio visualization, server-side multimodal fallback, and multilingual spoken responses.

---

## End-to-End Voice Pipeline

```text
Microphone Permission Prompt (Explicit Consent)
   │
   ├──► Web Audio AnalyserNode (16-Bar Live Frequency Spectrum + Timer)
   ├──► Browser SpeechRecognition (Live Interim Captions in Selected Locale)
   └──► MediaRecorder WebM/WAV Capture (Simultaneous Fallback)
          │
          ▼
   Has browser STT transcript?
     ├── YES ──► SSE Stream (`POST /api/assistant/stream`)
     └── NO  ──► Audio Upload (`POST /api/assistant/voice`, optional Gemini Audio STT)
          │
          ▼
   UrjaNexAgentOrchestrator ──► `reply` (Rich Markdown UI) + `speech_text` (TTS Clean)
          │
          ▼
   Web Speech Synthesis (`window.speechSynthesis`, 1.0x / 1.2x, Indian Locale Matching)
```

---

## Supported Speech Locales (`SUPPORTED_LANGUAGES`)

| Code | Language | Speech Tag | Code | Language | Speech Tag |
|---|---|---|---|---|---|
| `en` | English | `en-IN` | `kn` | Kannada | `kn-IN` |
| `hi` | Hindi | `hi-IN` | `ml` | Malayalam | `ml-IN` |
| `bn` | Bengali | `bn-IN` | `pa` | Punjabi | `pa-IN` |
| `ta` | Tamil | `ta-IN` | `or` | Odia | `or-IN` |
| `te` | Telugu | `te-IN` | `as` | Assamese | `as-IN` |
| `mr` | Marathi | `mr-IN` | `ur` | Urdu | `ur-IN` |
| `gu` | Gujarati | `gu-IN` | | | |

---

## UI Controls

- **Voice-to-Voice Toggle:** Enables hands-free spoken replies automatically on voice queries.
- **Per-Message Listen / Stop:** Replay or cancel speech synthesis on any assistant message bubble.
- **Clear Conversation (`DELETE /api/assistant/history`):** Resets persisted session history cleanly.
