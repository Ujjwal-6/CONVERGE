<div align="center">

# CONVERGE

**A campus-first collaboration platform that matches students to real-world projects and research using AI.**

Discover teammates, get scouted for projects, and build a verifiable reputation — powered by semantic embeddings, not keyword search.
DEPLOYED LINK : https://converge.nitilvijay.me

</div>

---

## What is this?

Most students don't struggle to find *projects* — they struggle to find the **right people** to build them with. CONVERGE is a matching engine for campus collaboration: post a project or opportunity, upload your resume, and get ranked, explainable matches based on what you actually know and have built — not just which tags you clicked.

Under the hood, it's an AI matching microservice (Django + Google Gemini embeddings) sitting behind a Java backend and a React frontend, designed so semantic relevance always leads the ranking while structured signals like skills, experience level, and reputation refine — never override — it.

## How matching works

CONVERGE uses a two-phase matching engine, documented in full in [`converge/external/MATCHING_ALGORITHM.md`](converge/external/MATCHING_ALGORITHM.md):

**Phase 1 — Semantic Gate (hard filter)**
Every resume and project is reduced to a semantic summary and embedded into a 768-dimensional vector via Google's `text-embedding-004` model. A candidate must clear a cosine-similarity threshold (`0.35`) against the project embedding to be considered at all.

**Phase 2 — Composite Suitability Scoring**
Candidates who pass the gate are ranked by a weighted, fully explainable score:

```
FINAL_SCORE = 0.50 · Semantic  +  0.18 · Skill Match  +  0.12 · Experience Fit
            + 0.08 · Year Compatibility + 0.07 · Reputation + 0.05 · Availability
```

Design principles baked into the algorithm:
- **Semantic-first** — embeddings dominate ranking; structured signals only refine it.
- **No hard blocking** beyond the semantic gate — missing skills or experience degrade a score, they don't disqualify a candidate.
- **New users aren't punished** — reputation defaults to a neutral score until a track record exists.
- **Deterministic and explainable** — every match ships with a full score breakdown, not a black-box number.

Reputation itself is computed with a **Bayesian-smoothed peer rating system** (weighted across technical, reliability, communication, and initiative categories, pulled toward a prior mean until enough ratings accumulate), so a single early rating can't swing a profile.

## Architecture

CONVERGE is split into three services, developed independently and designed to communicate over a shared Postgres database and REST APIs:

```
┌─────────────────────┐      REST      ┌───────────────────────────┐
│   React Frontend     │ ─────────────▶ │   Spring Boot Backend      │
│   (converge-v2)       │                │   (core domain: users,     │
│   Vite + TS + Tailwind│                │   projects, auth)          │
└─────────────────────┘                └──────────────┬──────────────┘
                                                        │ shared Postgres
                                                        ▼
                                        ┌───────────────────────────┐
                                        │  Django ML Microservice    │
                                        │  (converge/)                │
                                        │  · Resume/project parsing   │
                                        │  · Gemini embeddings        │
                                        │  · Matching engine          │
                                        │  · Ratings & reputation     │
                                        └───────────────────────────┘
```

| Layer | Stack | Responsibility |
|---|---|---|
| **Frontend** (`converge-v2/`) | React 18, TypeScript, Vite, Tailwind, lucide-react | Login/signup, dashboard, project feed, teammate inbox, resume upload, "Hall of Fame" |
| **ML microservice** (`converge/`) | Django 5, Django REST Framework, PostgreSQL, `google-genai`, scikit-learn, NumPy | Resume/project parsing, OCR, embedding generation, candidate matching, Bayesian ratings |
| **Core backend** | Spring Boot (Java), MySQL/PostgreSQL | Users, projects, and auth — the Django service reads/writes parsed JSON and embeddings against the same database |

## Key features

- **AI resume parsing** — PDF resumes are OCR'd (`pdf2image` + `pytesseract`) and structured into a canonical JSON schema (skills, projects, experience level, availability) using Gemini.
- **Semantic project matching** — projects and resumes are embedded into the same vector space so relevance is measured by meaning, not exact keyword overlap.
- **Explainable rankings** — every match returns a full breakdown of the six weighted signals that produced it.
- **Peer reputation system** — post-project ratings across multiple categories feed a Bayesian-smoothed global trust score.
- **Explore / Inbox / My Projects dashboard** — browse open opportunities, manage incoming teammate requests, and track projects you're part of.
- **Post an opportunity** — list a project, research collaboration, or open-source initiative and get AI-ranked candidate suggestions.

## Repository layout

```
CONVERGE/
├── converge/                  # Django ML microservice
│   ├── converge/              # Project settings, root URLs
│   ├── projects/              # Project embeddings + matching API
│   ├── resumes/               # Resume JSON ingestion API
│   ├── ratings/               # Peer rating + reputation API
│   └── external/              # Standalone ML scripts (parsing, embedding,
│                               # matching, clustering, OCR) + algorithm docs
└── converge-v2/                # React + TypeScript frontend
    ├── components/             # Dashboard, Login, Signup, tab views
    ├── services/                # API client
    └── types.ts                # Shared frontend/ML type contracts
```

## Getting started

### ML microservice (`converge/`)

```bash
cd converge
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` with:

```
GEMINI_API_KEY=your_gemini_api_key
DB_NAME=...
DB_USER=...
DB_PASSWORD=...
DB_HOST=...
DB_PORT=...
```

```bash
python manage.py migrate
python manage.py runserver
```

Key endpoints:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/` | GET | Health check + endpoint index |
| `/api/resume/json/` | POST | Upsert parsed resume JSON |
| `/api/project/embed/` | POST | Generate a project's embedding |
| `/api/project/match/<project_id>/?top=5` | GET | Ranked, explainable candidate matches |
| `/api/ratings/submit/` | POST | Submit a peer rating |
| `/api/ratings/user/<ratee_id>/` | GET | Get a user's Bayesian-smoothed global rating |

You can also run the matcher standalone against fixture data:

```bash
python3 external/match_users_to_projects.py proj_694740e0
```

### Frontend (`converge-v2/`)

```bash
cd "converge-v2 (8)"
npm install
```

Set `GEMINI_API_KEY` in `.env.local`, then:

```bash
npm run dev
```

> The frontend expects a Spring Boot backend (Java 17+, Maven, MySQL/Postgres) for core auth/project/user data — see `requirements.txt` in that directory for backend dependency notes.
