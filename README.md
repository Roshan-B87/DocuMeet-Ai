# DocuMeet AI

> Multi-agent document debate powered by NVIDIA NIM

[![GitHub](https://img.shields.io/badge/GitHub-DocuMeet--Ai-181717?logo=github)](https://github.com/Roshan-B87/DocuMeet-Ai)

Upload 2–3 documents, assign them AI personas, and watch them argue, collaborate, and synthesize answers to your questions — against a stunning starry backdrop.

---

## How It Works

DocuMeet-AI turns uploaded PDF and TXT documents into document-specific AI personas:

1. **Document extraction** - The FastAPI backend extracts text from each uploaded file.
2. **Opening perspectives** - One agent per document answers the question from its own source material.
3. **Rebuttals and discussion** - Each agent receives the other agents' opening responses and adds agreement, challenges, or additional insight.
4. **Moderator synthesis** - A separate moderator agent identifies agreements, disagreements, recommendations, and produces one balanced answer.

The backend uses the OpenAI-compatible NVIDIA NIM API with `openai/gpt-oss-120b`. It also exposes the model's `reasoning_content` to the frontend when the provider returns it.

## Tech Stack

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS
- **Backend:** FastAPI, Python
- **AI:** NVIDIA NIM via the OpenAI-compatible API
- **Model:** `openai/gpt-oss-120b`
- **Document parsing:** `pypdf`
- **Styling:** Aceternity-style animated star background and glassmorphism

## Repository

- [GitHub: Roshan-B87/DocuMeet-Ai](https://github.com/Roshan-B87/DocuMeet-Ai)

---

## 🚀 Quick Start

### 1. Start the Backend

Set the required environment variable before starting the API:

```bash
# backend/.env
NVIDIA_API_KEY=your_nvidia_api_key
```

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

Backend runs at: `http://localhost:8000`
Health check: `http://localhost:8000/health`

### 2. Start the Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs at: `http://localhost:3000`

---

## 🐳 Docker

Dockerfiles and `.dockerignore` files are included for both services.

### Backend

```bash
cd backend
docker build -t documeet-backend .
docker run --rm -p 8000:8000 --env-file .env documeet-backend
```

### Frontend

```bash
cd frontend
docker build -t documeet-frontend .
docker run --rm -p 3000:3000 documeet-frontend
```

The frontend expects the backend at `http://localhost:8000` from the browser.

---

## 📁 Project Structure

```
DocuMeet-Ai-main/
├── backend/
│   ├── main.py          # FastAPI endpoints
│   ├── agents.py        # Multi-agent debate logic
│   ├── parser.py        # PDF/TXT text extraction
│   ├── requirements.txt
│   └── .env             # NVIDIA_API_KEY (never commit!)
│
└── frontend/
    ├── app/
    │   ├── page.tsx         # Page 1: Landing
    │   ├── setup/page.tsx   # Page 2: Setup
    │   └── debate/page.tsx  # Page 3: Debate Arena
    └── components/ui/
        ├── shooting-stars.tsx
        └── stars-background.tsx
```

---

## 🔌 API Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/health` | Health check |
| POST | `/upload` | Upload 2–3 PDF/TXT files → returns extracted text |
| POST | `/debate` | Run 2-round debate + synthesis → returns full results |

---

## 🎨 Features

- **3-page app**: Landing → Setup → Debate Arena
- **Aceternity UI**: Shooting stars + twinkling star background
- **Document upload**: PDF and TXT, 2–3 files
- **User-defined personas**: Name each agent yourself
- **2 debate rounds**: Opening perspectives + Rebuttals
- **Thinking panels**: See the AI's `reasoning_content` before answers
- **Final synthesis**: Moderator AI produces unified conclusion
- **Glassmorphism UI**: Dark mode with agent-colored glow effects
