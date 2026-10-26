# Tech Stack

> **Version:** 1.1 | **Date:** 26 October 2026

---

## 1. Full Technology Table

| Layer | Technology | Purpose | File(s) |
|-------|-----------|---------|---------|
| **Frontend framework** | React + TypeScript + Vite | Officer application and typed UI | `frontend/src/` |
| **Routing** | React Router | Public auth routes and protected workspace | `frontend/src/App.tsx` |
| **Styling** | Tailwind CSS | Responsive layout and design tokens | `frontend/src/styles.css` |
| **UI primitives** | shadcn/ui | Forms, sidebar, dialog, sheet, tables, badges | `frontend/src/components/` |
| **Server state** | TanStack Query | Fetching, invalidation, retries, stale state | `frontend/src/` |
| **Forms** | React Hook Form + Zod | Client form state and validation feedback | `frontend/src/` |
| **Charts** | Recharts + shadcn chart wrappers | Received/disposal trends and report views | `frontend/src/` |
| **Icons** | lucide-react | Functional interface icons | `frontend/src/` |
| **Animations** | framer-motion | Row and filter transitions | `frontend/src/` |
| **Auth background** | Three.js | Decorative dot field on login screen | `frontend/src/` |
| **API server** | Python + Flask | Authentication, authorization, workflows | `backend/app/api.py` |
| **Workflow extension** | Flask Blueprint (`workflow`) | Proceedings, compliance, milestones, dispatch | `backend/app/workflow.py` |
| **Persistence ORM** | SQLAlchemy + Alembic | Models, transactions, schema migration | `backend/app/models.py`, `backend/migrations/` |
| **Database** | PostgreSQL via Neon | Shared multi-user source of truth | Neon cloud |
| **DB driver** | psycopg | PostgreSQL connection | `backend/requirements.txt` |
| **Input validation** | Pydantic v2 | Explicit server-side request/response validation | `backend/app/api.py` |
| **Password hashing** | Argon2id (argon2-cffi) | Password hashing with library-managed random salts | `backend/app/api.py` |
| **Session encryption** | Cryptography (Fernet) | MFA secret encryption | `backend/app/auth.py` |
| **MFA** | TOTP via PyOTP | Time-based one-time passwords | `backend/app/auth.py` |
| **Matching baseline** | scikit-learn + SciPy | TF-IDF sparse features and cosine similarity (research baseline) | `backend/app/matching.py` |
| **Sentence Transformer** | sentence-transformers | Sentence embeddings (`all-MiniLM-L6-v2`) | `backend/app/matching.py` |
| **Cross-Encoder** | sentence-transformers CrossEncoder | Pair reranking (`ms-marco-MiniLM-L6-v2`) | `backend/app/matching.py` |
| **PyTorch** | torch (CPU) | Model inference backend | `backend/app/matching.py` |
| **Vector ops** | NumPy | Exact cosine dot-product top-k retrieval | `backend/app/matching.py` |
| **SLA calculation** | Python + zoneinfo | Timezone-aware business/elapsed deadline arithmetic | `backend/app/sla.py` |
| **Background jobs** | DB-backed job table + Python worker | Matching, notifications, deadline checks | `backend/app/jobs.py`, `backend/worker.py` |
| **Document storage** | Neon S3-compatible Object Storage | Private evidence files behind authorized access | `backend/app/storage.py`, `backend/app/documents.py` |
| **Rate limiting** | Flask-Limiter + Redis | In-memory local; shared Redis in production | `backend/app/rate_limits.py` |
| **WSGI server** | Gunicorn (production) | Serve Flask behind HTTPS reverse proxy | `backend/serve.py` |
| **API contract** | OpenAPI | Client/server agreement | `backend/openapi.py` |
| **Frontend checks** | ESLint + TypeScript | Static analysis | `frontend/tsconfig.json` |
| **Frontend tests** | Vitest + React Testing Library | UI unit tests | `frontend/tests/` |
| **Backend tests** | pytest | Workflow, permission, transaction, algorithm tests | `backend/tests/` |
| **E2E tests** | Playwright | Officer journey and accessibility checks | `frontend/tests/` |
| **Container** | Docker Compose | Reproducible local deployment | `compose.yaml`, `Dockerfile` |
| **Model download** | huggingface_hub | Pinned model download at setup time | `backend/download_models.py` |

---

## 2. Frontend Structure

```
frontend/
├── src/
│   ├── App.tsx               ← Main router, all screens (60 KB — single-file SPA)
│   ├── main.tsx              ← React entry point
│   ├── styles.css            ← Global Tailwind + custom CSS
│   ├── components/           ← Reusable UI primitives (shadcn-based)
│   ├── features/             ← Feature-specific components
│   └── lib/                  ← API client, date formatting, utilities
├── api/                      ← Vercel serverless proxy functions
├── public/                   ← Static assets
├── index.html                ← Entry HTML
├── vite.config.ts            ← Vite + React plugin config
├── tsconfig.json             ← TypeScript settings
├── vercel.json               ← Vercel deployment config
└── package.json
```

---

## 3. Backend Structure

```
backend/
├── app/
│   ├── __init__.py           ← App factory (create_app), all config
│   ├── models.py             ← All SQLAlchemy ORM models
│   ├── api.py                ← Main Flask Blueprint (all core routes)
│   ├── auth.py               ← Session management, decorators, scope checks
│   ├── workflow.py           ← Proceedings, compliance, milestones Blueprint
│   ├── matching.py           ← Hybrid Semantic Complaint Matching pipeline
│   ├── jobs.py               ← Job queue tick(), SLA monitor(), bottleneck detection
│   ├── sla.py                ← Deadline arithmetic (elapsed + business modes)
│   ├── documents.py          ← Attachment quarantine scan logic
│   ├── storage.py            ← S3-compatible storage adapter (Neon / local)
│   ├── administration.py     ← Admin routes: user provisioning, role management
│   ├── cli.py                ← Flask CLI commands (seed, export, admin)
│   ├── rate_limits.py        ← Flask-Limiter configuration
│   └── security.py           ← Security utilities
├── migrations/               ← Alembic migration scripts
├── tests/                    ← pytest test suite
├── serve.py                  ← Gunicorn entry point
├── worker.py                 ← Background worker loop
├── migrate.py                ← Run Alembic migrations
├── download_models.py        ← Download + pin ML models from HuggingFace
├── requirements.txt          ← Core dependencies
├── requirements-models.txt   ← sentence-transformers + torch
├── requirements-test.txt     ← pytest + testing tools
├── render.yaml               ← Render deployment blueprint
└── .env.example              ← Configuration reference (no secrets)
```

---

## 4. Configuration Inventory

| Variable | Purpose | Location |
|----------|---------|----------|
| `DATABASE_URL` | Pooled Neon Postgres connection | Backend env |
| `DATABASE_URL_UNPOOLED` | Direct connection for migrations | Backend env |
| `SECRET_KEY` | Flask/CSRF secret | Backend env |
| `MFA_ENCRYPTION_KEY` | Fernet key for MFA secret encryption | Backend env |
| `APP_ORIGIN` | Expected browser origin (CORS/CSRF) | Backend env |
| `APP_ENV` | `development` or `production` | Backend env |
| `COOKIE_SECURE` | `true` for HTTPS deployment | Backend env |
| `API_HOST` | `0.0.0.0` in production | Backend env |
| `SESSION_TTL_SECONDS` | Session expiry policy | Backend env |
| `STORAGE_BACKEND` | `neon` or `local` | Backend env |
| `STORAGE_BUCKET` | `assets` (Neon bucket name) | Backend env |
| `NEON_STORAGE_ACCESS_KEY_ID` | Neon S3-compatible key | Backend env |
| `NEON_STORAGE_SECRET_ACCESS_KEY` | Neon S3-compatible secret | Backend env |
| `NEON_STORAGE_ENDPOINT` | Neon S3-compatible endpoint | Backend env |
| `NEON_STORAGE_REGION` | Neon storage region | Backend env |
| `MODEL_PATH` | Path to downloaded ML model artifacts | Backend env |
| `RATE_LIMIT_STORAGE_URI` | Redis URL for shared rate limits | Backend env |
| `VITE_API_BASE_URL` | `/api` (frontend) | Frontend env |
| `BACKEND_URL` | Render service URL (Vercel proxy) | Vercel env |

> ⚠️ **Never put `DATABASE_URL`, storage keys, or `BACKEND_URL` in any `VITE_*` variable.** The browser bundle must not contain secrets.

---

## 5. Key Design Decisions

### Authentication
- Opaque server-side sessions stored in PostgreSQL
- Token digest stored in DB (not the raw token)
- Token delivered only via `HttpOnly` cookie
- `Secure` in HTTPS, appropriate `SameSite`, CSRF validation
- Idle + absolute expiry; rotation on privilege change; revocation on logout

### State Management
- **TanStack Query** owns all server-fetched domain data
- **React local state** owns expansion, dialogs, transient inputs
- **URL parameters** own shareable filters
- Identity-dependent caches cleared on session change

### Job Processing
- Database-backed job table (no Redis/Celery dependency for baseline)
- `SKIP LOCKED` for multi-worker safety on PostgreSQL
- At-least-once delivery with idempotent processing
- Exponential backoff on failure (max 3 attempts)

### Model Inference
- **Fully local** — no external API calls during inference
- CPU-only (`device="cpu"`)
- `local_files_only=True`, `trust_remote_code=False`
- Models pinned by exact HuggingFace commit SHA

### Vector Search
- **Exact NumPy dot product** over institution-scoped embeddings
- No separate vector database required at demo scale
- Approximate indexing (FAISS, etc.) deferred until measured scale requires it

---

## 6. Dependencies Summary

### Python (`backend/requirements.txt`)

```
flask, flask-sqlalchemy, flask-limiter
sqlalchemy, alembic, psycopg[binary]
pydantic
argon2-cffi
cryptography, pyotp          # MFA
boto3                        # Neon S3-compatible storage
gunicorn                     # Production WSGI
```

### Python Models (`backend/requirements-models.txt`)

```
sentence-transformers
torch (CPU)
scikit-learn                 # TF-IDF baseline
numpy
```

### Node (`frontend/package.json`)

```
react, react-dom, react-router-dom
@tanstack/react-query
react-hook-form, zod
tailwindcss, shadcn/ui
recharts
framer-motion
lucide-react
three                        # Login background
typescript, vite
```
