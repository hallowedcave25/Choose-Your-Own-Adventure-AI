# Backend — Choose Your Own Adventure AI

FastAPI backend that generates interactive branching stories using OpenAI's GPT-4o-mini via LangChain.

## Structure

- `core/` — Configuration, AI prompts, and story generation engine
- `db/` — Database connection and session management
- `models/` — SQLAlchemy ORM models (Story, StoryNode, Job)
- `routers/` — API route handlers for stories and jobs
- `schemas/` — Pydantic schemas for request/response validation

## API Endpoints

- `POST /api/story` — Generate a new story with a given theme
- `GET /api/story/{id}` — Retrieve a story by ID
- `GET /api/job/{id}` — Check story generation job status

## Setup

```bash
# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Add your OPENAI_API_KEY to .env

# Run
python main.py
```

See the [root README](../README.md) for full setup instructions.
