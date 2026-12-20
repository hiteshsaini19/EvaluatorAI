<div align="center">

# 🧠 EvaluatorAI

**Free AI-written, timed multiple-choice tests for screening candidates.**

Pick subjects, difficulty and a time limit. AI writes the questions. Share one link and see every score.

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.121-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Gemini](https://img.shields.io/badge/AI-Gemini-8E75B2?logo=googlegemini&logoColor=white)

[Features](#-features) · [How it works](#-how-it-works) · [Quick start](#-quick-start) · [Configuration](#-configuration) · [API](#-api-overview) · [Deployment](#-deployment)

</div>

---

## ✨ Features

| | |
|---|---|
| 🤖 **AI test generation** | One click writes the whole test from each subject's scope and Easy / Medium / Hard rubric, using example questions as style guides. |
| ✅ **Checked questions** | Exactly 4 options and one valid answer, no duplicates, no "all of the above". Correct answers are spread evenly across A–D. |
| ⏱️ **Two server-side timers** | **Test duration** per candidate, with auto-submit at zero, and **link validity**, which blocks new starts while letting anyone mid-test finish. |
| 💾 **Auto-save and resume** | Every answer is saved as it's chosen. A refresh resumes with the exact time left, and changing the computer clock doesn't help. |
| 📱 **Works on phones** | Responsive creator pages and candidate test screen, with code shown in monospace. |
| 📊 **Results** | Score, status, time used, unanswered questions and a per-question breakdown with explanations. |
| 🔒 **Ownership and hardening** | Creators only see their own tests. Rate-limited login and sign-up, restricted CORS, bcrypt passwords and JWT sessions. |
| 💸 **Zero running cost** | Built for free tiers: daily AI quotas, no background workers and a "waking up the server" notice for cold starts. |

## 🔄 How it works

```mermaid
flowchart LR
    A[Creator signs up] --> B[Chooses subjects,<br/>difficulty, duration,<br/>link validity]
    B --> C[AI writes and<br/>checks questions]
    C --> D[Review and<br/>remove questions]
    D --> E[Share link]
    E --> F[Candidate enters<br/>name + email]
    F --> G[Timed test,<br/>auto-saved]
    G --> H[Submit or<br/>auto-submit]
    H --> I[Creator sees<br/>results]
```

**👩‍💼 Test creators** sign up, generate a test from **24 subjects in 8 groups**, review every question with its answer and explanation, remove any they don't want (until the first candidate starts), share the link and follow the results.

**🧑‍💻 Candidates** open the link, enter their name and email, and take the test once. The timer starts when the server confirms the start, and the test submits itself when time runs out.

**🛠️ Admin** (the platform owner) manages the example question bank the AI uses as style examples, and can see all tests and results.

> **No AI key?** Tests are drawn from the built-in example bank (144 questions) instead, so everything still works locally.

## 🧰 Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS, shadcn/ui |
| Backend | FastAPI, SQLAlchemy 2, Alembic, Pydantic 2, JWT (python-jose), bcrypt |
| Database | PostgreSQL |
| AI | Any OpenAI-compatible chat API: Google Gemini (default), Groq, OpenRouter. The client uses only the Python standard library. |
| Hosting (planned) | Neon (database), Render (backend), Vercel (frontend) |

## 📁 Project structure

```
EvaluatorAI/
├── backend/
│   ├── app/
│   │   ├── ai/            # prompt, AI client, reply checks, daily quotas
│   │   ├── data/          # subject catalogue + starter example questions
│   │   ├── routes/        # auth, users, subjects, questions, tests, results, public candidate API
│   │   ├── attempts.py    # timers, scoring and attempt life cycle
│   │   ├── generation.py  # question blueprint per subject × difficulty
│   │   ├── rate_limit.py  # per-IP login / sign-up limits
│   │   └── main.py        # FastAPI app, CORS, /health
│   ├── migrations/        # Alembic migrations (the only source of the schema)
│   ├── seed.py            # roles, subjects, example questions, demo users
│   └── requirements.txt
├── frontend/
│   └── src/
│       ├── app/           # pages (App Router)
│       ├── components/    # app shell, candidate screens, shadcn/ui primitives
│       └── lib/           # API client, auth hooks, shared types
├── render.yaml            # Render blueprint for the backend
├── PROJECT_PLAN.md        # product plan and phases
└── CHANGELOG.md           # what each phase delivered
```

## 🚀 Quick start

**Prerequisites:** Python 3.11+, Node.js 20+, PostgreSQL.

### 1. Database

```powershell
psql -U postgres -c "CREATE DATABASE interview_test_db;"
```

### 2. Backend

```powershell
cd backend
python -m venv venv
.\venv\Scripts\python -m pip install -r requirements.txt
```

Create `backend/.env` (see [Configuration](#-configuration) for every option):

```env
DATABASE_URL=postgresql://postgres:YOUR_PG_PASSWORD@localhost:5432/interview_test_db
SECRET_KEY=change-me-to-any-long-random-string
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60

# Leave AI_API_KEY empty to use the example question bank
AI_PROVIDER=gemini
AI_API_KEY=
```

Create the schema, seed the data and start the API:

```powershell
.\venv\Scripts\alembic upgrade head
.\venv\Scripts\python seed.py
.\venv\Scripts\uvicorn app.main:app --reload --port 8000
```

📘 API docs: http://localhost:8000/docs · ❤️ Health check: http://localhost:8000/health

### 3. Frontend

```powershell
cd frontend
npm install
```

Create `frontend/.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

```powershell
npm run dev
```

Open **http://localhost:3000**. Keep port 3000, because it's the origin the backend allows locally.

### Demo accounts

`seed.py` is safe to re-run. It creates two demo users. **Change their passwords before any real deployment.**

| Role | Email | Password |
|---|---|---|
| Admin | `admin@gmail.com` | `admin123` |
| Creator | `creator@gmail.com` | `creator123` |

## ⚙️ Configuration

All backend settings live in `backend/.env`.

| Variable | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | *required* | PostgreSQL connection string (`postgres://` URLs are accepted too) |
| `SECRET_KEY`, `ALGORITHM`, `ACCESS_TOKEN_EXPIRE_MINUTES` | *required* | JWT signing and session length |
| `FRONTEND_URL` | none | Deployed frontend address(es), comma-separated, allowed by CORS. `http://localhost:3000` is always allowed |
| `AI_PROVIDER` | `gemini` | `gemini`, `groq` or `openrouter` |
| `AI_MODEL` | provider default | `gemini-3.8-flash` for Gemini, `openai/gpt-oss-120b` for Groq. Required for OpenRouter |
| `AI_API_KEY` | empty | Get a Gemini key at https://aistudio.google.com/apikey. Empty means the question bank is used |
| `AI_BASE_URL` | provider default | Any other OpenAI-compatible endpoint |
| `AI_DAILY_LIMIT_PER_USER` | `5` | Successful AI tests per creator per day (Admin has no limit) |
| `AI_DAILY_LIMIT_GLOBAL` | `50` | AI attempts per day for everyone; keep it inside the provider's free quota |
| `AI_TIMEOUT_SECONDS` | `90` | Time limit per AI request |
| `AI_QUESTIONS_PER_CALL` | `20` | Bigger tests are split into several requests |
| `AI_MAX_PARALLEL_CALLS` | `3` | Requests run at the same time |
| `AI_MAX_OUTPUT_TOKENS` | `16000` | Reply length limit per request |
| `AI_RESPONSE_FORMAT` | `json_object` | Set to `none` for providers that reject JSON mode |
| `SQL_ECHO` | `false` | `true` logs every SQL statement |

Daily AI limits reset at 00:00 UTC.

The frontend needs a single variable, `NEXT_PUBLIC_API_URL`, in `frontend/.env.local`.

## 🔌 API overview

| Area | Endpoints |
|---|---|
| Accounts | `POST /auth/signup` · `POST /auth/login` · `GET /auth/me` |
| Catalogue | `GET /subjects/` · Admin: `/questions/` (CRUD, filters, search) |
| Tests | `POST /tests/generate` · `GET /tests/generation-quota` · `GET /tests/my-tests` · `GET /tests/{code}` · `DELETE /tests/{id}/questions/{question_id}` · `DELETE /tests/{id}` |
| Candidates (public) | `GET /public/tests/{code}` · `POST /public/tests/{code}/start` · `GET /public/attempts/{token}` · `PUT /public/attempts/{token}/answers` · `POST /public/attempts/{token}/submit` |
| Results | `GET /candidates/results?test_code=` · `GET /candidates/result/{id}` · `DELETE /candidates/response/{id}` |

Full interactive docs are served at `/docs` by the running backend.

## 🖥️ Pages

| Route | Who | What |
|---|---|---|
| `/` | everyone | Landing page when logged out, dashboard when logged in |
| `/login`, `/signup` | everyone | Creator accounts |
| `/tests` | creator | My Tests: status, attempts, Share / View / Results / Delete |
| `/tests/new` | creator | Create Test, with the daily AI quota banner |
| `/tests/[code]` | creator | Questions with answers and explanations; remove questions |
| `/results`, `/results/[id]` | creator | Results list (filter with `?test=CODE`) and per-question breakdown |
| `/subjects`, `/questions` | admin | Subject catalogue and example question bank (with CSV import) |
| `/candidate/[code]` | candidate | Entry screen (plus invalid, expired and already-taken screens) |
| `/candidate/[code]/start` | candidate | The timed test |

Useful frontend commands: `npm run build` (production build with type-check) and `npm run lint`.

## ☁️ Deployment

Planned on free tiers:

1. **Database:** create a Neon PostgreSQL database.
2. **Backend:** deploy to Render as a free web service from [`render.yaml`](render.yaml), with the environment variables above. Run `alembic upgrade head` and `python seed.py` once.
3. **Frontend:** import into Vercel with Root Directory `frontend` and `NEXT_PUBLIC_API_URL` set to the backend URL.
4. Set `FRONTEND_URL` on the backend to the Vercel address.

## 🗺️ Status

- [x] Accounts, subject catalogue and ownership
- [x] Timed tests, candidate flow and results
- [x] AI generation with daily quotas
- [x] Phone layout, rate limits and production polish
- [ ] Quality check of AI-written tests with a real API key
- [ ] Free deployment (Neon, Render, Vercel)

Details are in [PROJECT_PLAN.md](PROJECT_PLAN.md) and [CHANGELOG.md](CHANGELOG.md).
