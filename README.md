# LearnWeave — starter repository

This is the Stage 2 starter scaffold: one Next.js web app, one FastAPI API, and PostgreSQL for local development.

## Prerequisites
- Git
- Node.js 20+ and npm
- Python 3.11+
- Docker Desktop or Docker Engine + Compose

## 1. Configure
Copy `.env.example` to `.env`. The example contains local development values only.

## 2. Start PostgreSQL
```bash
docker compose up -d db
```
hello
## 3. Start the API
```bash
cd backend
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```
API health: http://localhost:8000/api/v1/health

## 4. Start the web app
In a second terminal:
```bash
cd frontend
npm install
npm run dev
```
Open http://localhost:3000

## 5. Run backend tests
```bash
cd backend
pytest
```

## Important
- This scaffold is not production-ready and does not yet implement authentication.
- Do not expose the API or database publicly.
- Do not put provider API keys in frontend environment variables.
- Next implementation stage: database settings + Alembic, then registration/approval and server-side RBAC.
