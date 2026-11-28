# JobPath AI

A multi-agent career assistant that turns an uploaded resume into a structured profile, discovers remote jobs, ranks matches, explains skill gaps, suggests resume improvements, and helps track applications. The project combines FastAPI, LangGraph, custom MCP servers, PostgreSQL, Groq, and Streamlit.

> **Trust rule:** resume content is untrusted input. The extraction prompt forbids invented qualifications, Pydantic validates the structured profile, and match scores are calculated in Python. A match score is a ranking signal, not a probability of getting hired.

## Contents

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Architecture and workflow](#architecture-and-workflow)
- [Technology and repository layout](#technology-and-repository-layout)
- [Configuration](#configuration)
- [API and database](#api-and-database)
- [Testing](#testing)
- [Build phases](#build-phases)
- [Security and privacy](#security-and-privacy)
- [Troubleshooting](#troubleshooting)

## What it does

| Capability | Implementation |
|---|---|
| Resume upload | Extracts text from PDF or DOCX files up to 5 MB; detects scanned PDFs and reports parsing errors. |
| Profile extraction | Groq extracts skills, experience, education, projects, and suggested roles; Pydantic checks the result. |
| Candidate storage | Saves a candidate and resume in one transaction; an existing email updates the candidate. |
| Job discovery | A custom MCP server fetches live remote listings from Jobicy and normalizes the results. |
| Job matching | Scores explicit skill overlap and target-role title overlap; reports matched and missing skills. |
| Resume suggestions | Generates job-specific recommendations and reviews them against the candidate's evidence. |
| Application tracker | The career workspace MCP server can save jobs and update application status. |
| User interfaces | Streamlit dashboard and FastAPI endpoints, with interactive API docs at `/docs`. |

## Quick start

### Docker Compose

**Requirements:** Docker with Compose and a [Groq API key](https://console.groq.com).

```bash
git clone https://github.com/vivekmaurya001/JobPath-AI.git JobPath-AI
cd JobPath-AI
cp .env.example .env
# Edit .env and enter POSTGRES_PASSWORD and GROQ_API_KEY
docker compose up --build
```

In Windows PowerShell, use `Copy-Item .env.example .env` in place of `cp .env.example .env`.

| Service | Address |
|---|---|
| Streamlit | http://localhost:8501 |
| FastAPI | http://localhost:8001 |
| API docs | http://localhost:8001/docs |
| Health check | http://localhost:8001/health |

Compose starts PostgreSQL 17 (`db`, with the `postgres_data` volume and a health check), FastAPI (`backend`, host port 8001), and Streamlit (`streamlit`, host port 8501). Within the Compose network, Streamlit calls `http://backend:8000` through `JOBPATH_API_URL`.

```bash
docker compose ps
docker compose logs --tail 50 backend
docker compose down       # stop; retain database volume
docker compose down -v    # stop; delete database volume
```

Run migrations before the first upload:

```bash
docker compose exec backend python -m alembic upgrade head
```

### Local development

**Requirements:** Python 3.12, PostgreSQL, and a Groq API key. Create a database named `career_copilot`, and edit `DATABASE_URL` in `.env` to match your PostgreSQL connection.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt -r requirements-streamlit.txt
cp .env.example .env
# Edit .env: GROQ_API_KEY, POSTGRES_PASSWORD, and DATABASE_URL
python -m alembic upgrade head
python -m alembic current
uvicorn app.main:app --reload
```

Start the dashboard in another terminal with the virtual environment activated:

```bash
streamlit run ui/streamlit_app.py
```

Locally, the API docs are at http://127.0.0.1:8000/docs and Streamlit is at http://localhost:8501. For Windows PowerShell, create the environment with `py -3.12 -m venv .venv`, activate it with `.\.venv\Scripts\Activate.ps1`, and copy the template with `Copy-Item .env.example .env`.

## Architecture and workflow

```mermaid
flowchart TD
    UI["Streamlit UI"] --> API["FastAPI"]
    API --> Graph["LangGraph workflow"]
    Graph --> MCP["MCP servers: jobs and workspace"]
    MCP --> DB["PostgreSQL"]
    Graph --> DB
    API --> DB
```

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | Streamlit | Resume upload, job search, results, suggestions, and tracker |
| Backend | FastAPI | REST endpoints, validation, services, and error handling |
| AI orchestration | LangGraph | Shared workflow state and five ordered nodes |
| Tool integration | MCP client and two custom servers | Job discovery and career workspace tools |
| Storage | PostgreSQL and SQLAlchemy | Candidates, resumes, jobs, and applications |

The five LangGraph nodes run in this order:

1. **Job Discovery Agent:** fetches and stores normalized Jobicy listings.
2. **Job Matching Agent:** ranks jobs and explains matched and missing skills.
3. **Resume Optimization Agent:** suggests changes for the selected job.
4. **Quality Review Agent:** checks suggestions against resume evidence.
5. **Report Node:** returns results and any workflow errors.

Resume upload is a separate API flow: PDF or DOCX → text parser → Groq extraction → Pydantic validation → candidate and resume transaction → JSON response. A job search runs through the discovery MCP server, persists jobs, matches them, then produces and reviews recommendations.

The project includes the `pgvector` Python dependency, but the current schema has no vector columns and matching does not use embeddings. A pgvector-enabled database image and migration would be needed before adding semantic similarity.

## Technology and repository layout

**Stack:** Python 3.12, FastAPI, Uvicorn, SQLAlchemy 2, Alembic, PostgreSQL, Pydantic v2, pypdf, python-docx, LangChain Groq, LangGraph, MCP Python SDK, Streamlit, Docker Compose, and pytest. `pgvector` is installed as a dependency for possible later use.

```text
JobPath-AI/
├── agents/                  LangGraph workflow and its agents
├── app/
│   ├── api/                 REST routers
│   ├── core/                settings
│   ├── db/                  models and sessions
│   ├── mcp/                 MCP package
│   ├── schemas/             Pydantic schemas
│   ├── services/            parsing, extraction, storage, matching
│   └── main.py              FastAPI app and health endpoints
├── mcp_servers/             Job discovery and career workspace servers
├── migrations/              Alembic revisions
├── tests/                   pytest tests and runnable checks
├── ui/                      Streamlit dashboard
├── Dockerfile               Backend image
├── Dockerfile.streamlit     Dashboard image
├── docker-compose.yml       db, backend, streamlit
├── .dockerignore
├── .env.example             Environment template
├── alembic.ini
├── requirements.txt
├── requirements-streamlit.txt
├── requirements-dev.txt
└── README.md
```

## Configuration

Copy `.env.example` to `.env` and supply credentials. Git and Docker ignore `.env`; never commit secrets.

| Variable | Purpose |
|---|---|
| `GROQ_API_KEY` | Used for resume extraction and AI recommendations |
| `POSTGRES_PASSWORD` | Docker PostgreSQL password |
| `DATABASE_URL` | SQLAlchemy URL for local use; Compose overrides the host to `db` |
| `APP_NAME` | Name shown in API docs and `/health`; defaults to JobPath AI |
| `APP_ENV`, `DEBUG` | Optional app settings |
| `JOBPATH_API_URL` | Dashboard's backend URL; set by Compose to `http://backend:8000` |

The resume extractor currently selects `openai/gpt-oss-20b` in code. To change that model, edit `app/services/resume_intelligence.py`.

## API and database

FastAPI documents the current endpoints at `/docs`.

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Basic health check |
| GET | `/health/ready` | Database readiness check |
| POST | `/api/resumes/upload` | Parse, extract, validate, and save a resume |
| GET | `/api/resumes/{resume_id}` | Retrieve a saved resume record |
| GET | `/api/resumes/candidates/{candidate_id}` | Retrieve candidate and resume history |
| POST | `/api/jobpath-ai/run` | Discover jobs and produce a match and resume report |

Example upload response (fields depend on the resume):

```json
{
  "message": "Resume uploaded and processed successfully.",
  "candidate_id": 1,
  "resume_id": 1,
  "candidate": {
    "full_name": "Example Candidate",
    "email": "candidate@example.com",
    "experience_years": 3,
    "target_role": "Data Scientist",
    "skills": ["Python", "SQL", "Machine Learning"]
  },
  "resume_profile": { "full_name": "Example Candidate", "skills": ["Python", "SQL", "Machine Learning"] }
}
```

The database tables are `candidate_profiles`, `jobs`, `applications`, and `resumes`. Alembic manages schema changes:

```bash
python -m alembic revision --autogenerate -m "describe the change"
python -m alembic upgrade head
python -m alembic current
python -m alembic downgrade -1
```

Migrations are already initialized in this repository. Review autogenerated revisions before applying them; add a new revision instead of editing one already applied.

## Testing

```bash
python -m pip install -r requirements-dev.txt
python -m pytest tests/test_resume_parser.py -v
python -m pytest tests -v
```

Additional runnable checks include `python -m tests.test_resume_intelligence` (live Groq key and network required) and `python -m tests.test_candidate_service` (database, no Groq call). `python -m tests.test_resume_real_file` expects `data/sample_resume.pdf`; use a synthetic or redacted file and never commit a real resume.

## Build phases

1. **Project understanding and architecture:** scope, components, data flow, and technology choices.
2. **Repository and environment:** folders, virtual environment, dependencies, and configuration.
3. **Database and resume parsing:** PostgreSQL, SQLAlchemy, Alembic, and structured extraction.
4. **MCP servers:** tool discovery, calls, and a live job provider.
5. **Multi-agent workflow:** LangGraph state, matching, resume suggestions, and review.
6. **UI, testing, and deployment:** dashboard, integration checks, Compose, and documentation.

## Security and privacy

- Keep Groq and database credentials in `.env`, never in source control.
- Resumes contain personal data. Do not commit real files or log full resume text; tell users that text is sent to Groq for extraction.
- Treat resume text as data: the extraction prompt prohibits following instructions inside it, the extraction step has no tools, and output is validated.
- Accept only PDF or DOCX uploads up to 5 MB.
- Add authentication, per-user ownership checks, and rate limits before public deployment.

## Troubleshooting

| Problem | Check |
|---|---|
| `ModuleNotFoundError: No module named 'app'` | Run `python -m ...` from the repository root. |
| `JSONDecodeError` or invalid model output | Check the model response and extraction validation; Markdown fences are stripped. |
| `Input should be a valid string` for `graduation_year` | Check its validator in `app/schemas/resume.py`. |
| Groq 401 or 404 | Check `GROQ_API_KEY` and the configured model in `app/services/resume_intelligence.py`. |
| `type "vector" does not exist` | If you add vector columns, use a PostgreSQL image with pgvector and enable `CREATE EXTENSION IF NOT EXISTS vector;`. |
| Backend fails to start | Run `docker compose logs --tail 50 backend`; check `.env` and run migrations. |
| Dashboard cannot reach API | Check `CAREER_COPILOT_API_URL` and `/health` at the appropriate host port. |
| PowerShell blocks environment activation | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`. |

If this project helped you, consider starring the repository.
