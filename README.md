# ExcelMind Agent — AI-Powered Excel Analysis

Tự động phân tích file Excel và sinh báo cáo chuyên nghiệp bằng AI.

## 🚀 Quick Start

### Prerequisites
- Python 3.11+
- Docker & Docker Compose (optional)
- Git

### Local Setup (Recommended for Development)

1. **Clone repository & navigate**
   ```bash
   cd excelmind-agent
   ```

2. **Create & activate virtual environment**
   ```bash
   python -m venv .venv
   # Windows
   .\.venv\Scripts\Activate.ps1
   # macOS/Linux
   source .venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment**
   ```bash
   cp .env.example .env
   # Edit .env and add your API keys
   # - GROQ_API_KEY (free at groq.com)
   # - ANTHROPIC_API_KEY (optional, for Claude)
   # - OPENAI_API_KEY (optional, for GPT-4o)
   ```

5. **Setup local database & cache (optional)**
   ```bash
   # Option A: Using Docker
   docker run -d --name excelmind-postgres -e POSTGRES_PASSWORD=excelmind -p 5432:5432 postgres:16-alpine
   docker run -d --name excelmind-redis -p 6379:6379 redis:7-alpine
   
   # Option B: Using docker-compose (all services)
   docker-compose up -d
   ```

6. **Run backend (FastAPI)**
   ```bash
   cd backend
   uvicorn app.main:app --reload --port 8000
   # API docs: http://localhost:8000/docs
   ```

7. **Run frontend (React + Vite) — in another terminal**
   ```bash
   cd frontend
   npm run dev
   # Open browser: http://localhost:5173
   ```

### Using Docker Compose (All-in-One)

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f backend

# Stop all services
docker-compose down
```

Services:
- Backend API: `http://localhost:8000`
- Frontend: `http://localhost:8501`
- Database: `localhost:5432`
- Redis: `localhost:6379`

## 📚 API Documentation

Once backend is running:
- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

### Main Endpoints (MVP)

```
POST   /api/v1/upload        - Upload Excel file
POST   /api/v1/analyze       - Analyze uploaded file
GET    /api/v1/report/{id}   - Download generated report
WS     /api/v1/chat          - Chat interface (WebSocket)
```

## 📁 Project Structure

```
excelmind-agent/
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI entry point
│   │   ├── config.py            # Configuration
│   │   ├── api/routes/          # API endpoints
│   │   ├── agents/              # LangGraph agents
│   │   ├── services/            # Business logic
│   │   ├── models/              # Pydantic schemas
│   │   └── prompts/             # LLM prompts
│   ├── tests/                   # Unit tests
│   └── templates/               # Report templates
├── frontend/
│   ├── app.py                   # Streamlit main
│   ├── pages/                   # Streamlit pages
│   └── components/              # Reusable components
├── docs/                        # Documentation
├── data/                        # Uploads, reports, charts
├── docker-compose.yml           # Docker services
├── requirements.txt             # Python dependencies
├── pyproject.toml               # Project config
├── .env.example                 # Environment template
└── README.md                    # This file
```

## 🔑 Environment Variables

See `.env.example` for all available options. Key variables:

```env
LLM_PRIMARY=groq                    # Primary LLM: groq, claude, openai
GROQ_API_KEY=xxx                    # Groq API key
MAX_FILE_SIZE_MB=100                # Max upload size
SESSION_TTL_MINUTES=60              # Session timeout
DEBUG=true                          # Debug mode
```

## 🧪 Testing

```bash
# Run unit tests
pytest backend/tests/ -v

# With coverage
pytest backend/tests/ --cov=backend/app --cov-report=html
```

## 📊 Development

### Code Quality
```bash
# Format code
black backend frontend

# Lint code
ruff check backend frontend

# Type checking
mypy backend/app

# Sort imports
isort backend frontend
```

### Make changes
1. Create feature branch: `git checkout -b feature/feature-name`
2. Make changes with tests
3. Format & lint: `black . && ruff check . && mypy .`
4. Push: `git push origin feature/feature-name`
5. Create pull request

## 🐛 Troubleshooting

**Port 8000/8501 already in use:**
```bash
# Change port in command
uvicorn backend.app.main:app --port 8001
streamlit run frontend/app.py --server.port 8502
```

**Database connection error:**
```bash
# Check if PostgreSQL is running
docker ps | grep postgres
# Or manually start it
docker run -d -p 5432:5432 -e POSTGRES_PASSWORD=excelmind postgres:16-alpine
```

**Missing API keys:**
```bash
# Get free Groq API key from https://console.groq.com
# Add to .env file
echo "GROQ_API_KEY=your_key_here" >> .env
```

## 📝 License

MIT License - see LICENSE file for details

## 🤝 Contributing

Contributions welcome! Please follow the development guidelines above.

## 📧 Support

For issues, questions, or suggestions: Create an issue on GitHub or contact team@excelmind.com

---

**Status:** Alpha (Phase 1 MVP) | **Last Updated:** May 2026
