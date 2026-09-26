# 🎮 Choose Your Own Adventure AI

An AI-powered interactive storytelling game where players navigate through dynamically generated branching narratives. Powered by OpenAI's GPT-4o-mini, each playthrough creates a unique story with meaningful choices and multiple endings.

## 🏗️ Architecture

- **Backend**: Python / FastAPI with SQLAlchemy ORM and LangChain for AI integration
- **Frontend**: React + Vite
- **AI**: OpenAI GPT-4o-mini for story generation
- **Database**: SQLite (dev) / PostgreSQL (prod)

## 📁 Project Structure

```
Choose-Your-Own-Adventure-AI/
├── backend/
│   ├── core/           # Config, prompts, story generation logic
│   ├── db/             # Database connection and session management
│   ├── models/         # SQLAlchemy ORM models
│   ├── routers/        # FastAPI route handlers
│   ├── schemas/        # Pydantic request/response schemas
│   └── main.py         # App entrypoint
├── frontend/
│   ├── src/
│   │   ├── components/ # React components (StoryGame, ThemeInput, etc.)
│   │   ├── App.jsx     # Main app component
│   │   └── util.js     # API base URL config
│   └── index.html
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3.12+
- Node.js 18+
- An [OpenAI API key](https://platform.openai.com/api-keys)

### Backend Setup

```bash
cd backend

# Create and activate virtual environment
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# .venv\Scripts\activate   # Windows

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env and add your OPENAI_API_KEY

# Run the server
python main.py
```

The API will be available at `http://localhost:8000` with docs at `http://localhost:8000/docs`.

### Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Run the dev server
npm run dev
```

The frontend will be available at `http://localhost:5173`.

## 🔧 Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | Database connection string | `sqlite:///./database.db` |
| `API_PREFIX` | API route prefix | `/api` |
| `DEBUG` | Enable debug mode | `False` |
| `ALLOWED_ORIGINS` | CORS allowed origins (comma-separated) | `http://localhost:3000,http://localhost:5173` |
| `OPENAI_API_KEY` | Your OpenAI API key | *(required)* |

## 📝 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
