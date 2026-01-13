# ask-chess

AI Chess Coaching Application - Talk to chess positions like a human coach.

## Project Structure

```
ask-chess/
├── frontend/    # Next.js App Router (TypeScript + Tailwind)
├── backend/     # FastAPI + LangGraph (Python)
└── README.md
```

## Getting Started

### Backend

```bash
cd backend
uv sync
uv run uvicorn app.main:app --reload
```

### Frontend

```bash
cd frontend
pnpm install
pnpm dev
```

## Environment Variables

### Backend (.env)

```
LLM_PROVIDER=openai
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
STOCKFISH_PATH=/usr/local/bin/stockfish
```

### Frontend (.env.local)

```
NEXT_PUBLIC_API_URL=http://localhost:8000
```
