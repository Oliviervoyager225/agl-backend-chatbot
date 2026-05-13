# AGL Chatbot

RAG-first enterprise chatbot for **Africa Global Logistics (AGL)**.
Uses a scraped knowledge base with Gemini + Qdrant, and falls back to web search when needed.

## Architecture

```
User Query
   │
   ▼
┌─────────┐
│  agent   │ ◄── Gemini LLM + system prompt
└────┬─────┘
     │ tools_condition
     ▼
┌─────────┐
│  tools   │
│  ├ qdrant_search_tool  (tried FIRST)
│  └ web_search_tool     (fallback)
└────┬─────┘
     │
     ▼
┌─────────┐
│  agent   │ ──► Grounded answer with source citations
└─────────┘
```

**Stack:** Python 3.12 · LangGraph · Gemini (`gemini-3-flash-preview`) · Qdrant · Tavily · FastAPI · Gradio · pydantic-settings

## Setup

### Docker Compose (recommended)

```bash
git clone <repo-url> && cd agl_chatbot
cp .env.example .env
# Edit .env with your API keys

docker compose up --build    # Starts Qdrant + backend on http://localhost:7860
```

### Local development

```bash
uv sync --extra dev

cp .env.example .env
# Edit .env with your API keys

# Start Qdrant standalone
docker run -d -p 6333:6333 qdrant/qdrant
```

### Required environment variables

| Variable | Description |
|---|---|
| `GOOGLE_API_KEY` | Google AI / Gemini API key |
| `TAVILY_API_KEY` | Tavily search API key |
| `QDRANT_URL` | Qdrant server URL (default: `http://localhost:6333`) |

## Usage

All `python -m` commands must be run from the `src/` directory.

```bash
# Ingest scraped data into Qdrant (full re-index)
python -m backend.scripts.ingest

# Gradio web UI (http://localhost:7860)
python -m backend.gradio

# Terminal chatbot (interactive, streaming)
python -m backend.main

# FastAPI server (http://localhost:8000)
uvicorn backend.app.api:app --host 0.0.0.0 --port 8000

# Web crawler
python src/backend/utils/crawler.py                    # full crawl
python src/backend/utils/crawler.py --single <URL>     # single page
```

### FastAPI endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/health` | Readiness check |
| `POST` | `/chat` | Streaming chat (SSE) — body: `{"question": "...", "thread_id": "..."}` |
| `POST` | `/ingest` | Trigger document sync on demand |

## Testing

```bash
pytest -v                        # run all tests
pytest -v --cov=backend          # with coverage
ruff check src/ tests/           # lint
black --check src/ tests/        # format check
```
