# FastTrack HR Agent — Resume Screener (scaffold)

This repository contains a minimal scaffold for the "FastTrack HR Agent" — a Resume Parsing & Keyword Matching Service.

Structure
- backend/: FastAPI application with a /score-resume endpoint
- frontend/: Minimal Next.js app with two textareas and a Score Fit button
- docker-compose.yml: example for running the backend in Docker

Quick start (backend)

1. Create a Python virtual environment and install dependencies:

```powershell
python -m venv .venv; .venv\Scripts\Activate.ps1; pip install -r backend/requirements.txt
```

2. Run the FastAPI server:

```powershell
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Quick start (frontend)

1. From the `frontend` folder run:

```powershell
npm install
npm run dev
```

Notes
- The backend includes a small, dependency-free keyword overlap scorer in `backend/app/ai.py`.
- Optional LLM integration: set `USE_LLM=1` and provide `OPENAI_API_KEY` in the environment to attempt an OpenAI call. This is best-effort and will fall back to keyword scoring if the LLM call fails.
- A Dockerfile is provided for the backend; see `docker-compose.yml` for a simple example.
