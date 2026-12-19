# Kvarta Coffee Roastery

A full-stack recruitment assignment for a coffee roastery landing page. Customers submit enquiries and the application stores them in SQLite and notifies a manager via Telegram, including marketing attribution data.

## Technology

- Backend: Python 3.12, FastAPI, Pydantic, SQLAlchemy (async), aiosqlite, aiogram.
- Frontend: React 18, Vite, CSS.
- Infrastructure: Docker Compose, nginx, GitHub Actions, GitHub Container Registry.

## Architecture

```text
Browser -> nginx -> React application
                 -> FastAPI -> SQLite (persistent volume)
                            -> Telegram Bot API
```

The backend validates and normalizes Belarusian mobile phone numbers, records campaign parameters and referrers, and checks for duplicate submissions within ten minutes. Duplicate detection is protected by an asyncio lock within a single process.

A new lead is committed before the Telegram notification is scheduled. Temporary Telegram errors are retried up to three times. If delivery fails, the lead remains in the database. The frontend keeps the form values after an unsuccessful request so users can try again.

## Run locally

Requires Docker and Docker Compose.

```bash
docker compose up --build
```

Open http://localhost:8080. The API health check is at http://localhost:8080/api/health.

Telegram notifications are optional for local development. Set `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` in your local environment or an untracked .env file to enable them.

For backend development without Docker:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m uvicorn src.main:app --reload
```

In a separate terminal, from the repository root:

```bash
cd frontend
npm ci
npm run dev
```

The Vite development server proxies API requests to port 8000.

## API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | /api/leads | Validate and store a lead; return 201 for a new lead or 200 for a duplicate |
| GET | /api/health | Health check |

Validation errors return 422. Database write failures return 503.

## Tests

```bash
cd backend
python -m pytest -q
```

The existing tests cover Pydantic input validation, phone normalization, attribution fields and Telegram retry behavior. GitHub Actions runs tests before building container images and deploying to a configured server.

## Project structure

```text
backend/src/       FastAPI application, models, schemas and integrations
backend/tests/     Automated tests
frontend/          React application and nginx configuration
docker-compose.yml Container configuration
.github/workflows/ CI/CD
```

## Trade-offs and future improvements

This is a time-boxed assignment, not a production-ready CRM. SQLite is sufficient for the intended landing-page workload. Current deduplication is process-local; a multi-worker deployment would need database-level coordination. Telegram delivery uses in-process background tasks rather than a durable queue. Other improvements include database migrations, API integration tests, rate limiting, stricter CORS configuration and accessibility/performance improvements.

## AI-assisted development

Claude was used extensively to generate the frontend and much of the backend, with manual adjustments, integration work and review against the task requirements. The project includes automated tests and documents its limitations rather than claiming production guarantees.
