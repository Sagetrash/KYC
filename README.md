# OpenKYC

> **Automated Multi-Modal Identity Verification (KYC / V-CIP) Platform**  
> Built with open-source biometric models, Google Gemini, and zero-cost hosting.  
> **Live Demo:** https://kyc-wine-seven.vercel.app/

---

## Overview

**OpenKYC** is a multi-modal identity verification pipeline combining document OCR, facial biometrics, speaker verification, an interactive challenge-response call, and a weighted decision engine with a full audit trail and admin analytics dashboard.

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│                   FRONTEND (React 19 + TypeScript + Vite)                    │
│  Landing ─► 1. Document ─► 2. Selfie ─► 3. Voice ─► 4. AI Call ─► 5. Result  │
│                                                  └─► /admin Dashboard        │
└──────┬──────────────┬──────────────┬──────────────┬──────────────┬───────────┘
       │ Multipart    │ Canvas Frame │ 16 kHz WAV   │ 16 kHz WAV   │ JSON
┌──────▼──────────────▼──────────────▼──────────────▼──────────────▼───────────┐
│                         BACKEND (FastAPI + Python 3.13)                      │
│  OCR (Gemini) · YuNet + SFace · ECAPA-TDNN ONNX · faster-whisper · Decision  │
│                  SQLAlchemy (SQLite locally / Neon Postgres in prod)         │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Tech Stack

| Component | Technology | Role |
| :--- | :--- | :--- |
| **Backend** | [FastAPI](https://fastapi.tiangolo.com/) + Python 3.13 (`uv`) | Async REST API, session lifecycle, and ML inference |
| **Frontend** | [React 19](https://react.dev/), [Vite](https://vitejs.dev/), [Tailwind CSS v4](https://tailwindcss.com/) | Verification console, Tech Inspector, light/dark theme, `/admin` dashboard |
| **Frontend Tooling** | [Bun](https://bun.sh/) + [Oxlint](https://oxc.rs/) | Package manager, bundler, and linter |
| **Document OCR** | Google `gemini-3.1-flash-lite` (`google-genai`) | Structured ID extraction with automatic model fallback on 429/503 |
| **Face Detection** | OpenCV YuNet (`face_detection_yunet_2023mar.onnx`) | ID portrait detection & cropping |
| **Face Verification** | OpenCV SFace (`face_recognition_sface.onnx`) | 128-d face embedding cosine matching (`FACE_REC_THRESHOLD=0.30`) |
| **Voice Biometrics** | ECAPA-TDNN ONNX (`ecapa-speaker-v1.onnx`) + `librosa` | 192-d speaker embedding cosine matching (`VOICE_REC_THRESHOLD=0.65`) |
| **AI Call STT / TTS** | `faster-whisper` (`base.en`) + `window.speechSynthesis` | Server-side speech transcription (optional via `STT_ENABLED`) & browser TTS |
| **Persistence** | SQLAlchemy + SQLite / Neon Postgres (`DATABASE_URL`) | Session states, scores, and audit events |

---

## Verification Flow

1. **Document Upload & OCR**: Extracts `document_type`, `full_name`, `dob`, `document_number`, `expiry_date`, and `issuing_country` via Gemini, and crops the ID portrait with OpenCV YuNet.
2. **1:1 Face Verification**: Captures a live selfie and compares 128-d SFace embeddings against the ID portrait.
3. **Voice Biometrics**: Records enrollment and verification clips in-browser (16 kHz mono WAV) and compares 192-d ECAPA-TDNN speaker embeddings.
4. **AI Verification Call**: Generates challenge questions from extracted ID fields. Numeric and date answers are graded deterministically (preventing prompt injection from spoken input); free-text fields use a fenced Gemini judge.
5. **Decision Engine & Scorecard**: Calibrates per-vector scores with piecewise-linear scaling, applies weighted fusion and hard rules, records audit events, and wipes transient PII.
6. **Admin Dashboard (`/admin`)**: Displays KPIs, 7-day decision trends, signal quality metrics, and a filterable session explorer (gated by `ADMIN_API_KEY` when set).

---

## Getting Started

### Prerequisites
- **Python** `>= 3.13` with [uv](https://github.com/astral-sh/uv)
- **Bun** (or Node 20+)
- **Google Gemini API Key** from [Google AI Studio](https://aistudio.google.com/)

### Backend

```bash
cd backend
cp .env.example .env   # set GEMINI_API_KEY
uv sync
uv run uvicorn backend.main:app --reload --port 8000
```

- Interactive API docs: `http://localhost:8000/docs`
- ONNX models (YuNet, SFace, ECAPA-TDNN, and fbank matrix) are downloaded automatically on first use (ECAPA weights are SHA-256 verified).
- Run tests: `cd backend && uv run pytest -q`

### Frontend

```bash
cd frontend
bun install
bun dev
```

- Open `http://localhost:5173` (proxies `/api` to `:8000`).
- Lint & build: `cd frontend && bun run lint && bun run build`

---

## Privacy & Security

- **No Raw Media Persistence**: Raw ID images, selfies, and audio blobs are never written to the database.
- **Transient PII Wipe**: Extracted identity fields, voice embeddings, and call answers live only in `transient_*` columns for the active session and are wiped on finalization.
- **Injection-Resistant Grading**: User speech is treated as untrusted input; numeric/date challenges are graded deterministically without an LLM, and free-text answers are fenced in `<answer>` tags.

---

## Deployment

See [DEPLOY.md](DEPLOY.md) for deploying the database (Neon Postgres), backend (Docker), and frontend (Vercel).

---

## License

This project is licensed under the **MIT License**.
