# Setup and Deployment

> Complete guide to local development and production deployment on Vercel + Render + Neon.

---

## 1. Deployment Architecture

```
Browser
  │
  ▼
Vercel (React + Vite frontend)          Root Directory: frontend
  │  /api  →  serverless proxy
  ▼
Render (Flask API)                       Root Directory: backend
  ├─── Neon Postgres (DATABASE_URL)
  ├─── Neon Object Storage (NEON_STORAGE_*)
  └─── Shared Redis (RATE_LIMIT_STORAGE_URI)

Separate Render worker service
  └─── ML model artifacts (.runtime/models/)
```

---

## 2. Prerequisites

| Tool | Notes |
|------|-------|
| Python 3.11+ | Backend and worker |
| Node.js 20+ (patched release) | Frontend build, dev server |
| npm | Dependency management |
| Git | Version control |
| PostgreSQL | Local dev (or use Neon branch) |
| Neon account | Database + object storage |

---

## 3. Local Quick Start

### Step 1 — Python Environment

```powershell
cd "d:\Devanshi\Project 23()\models\t1"

python -m venv .venv
.venv\Scripts\python.exe -m pip install -r backend\requirements.txt
```

### Step 2 — Node Dependencies

```powershell
npm ci
npm --prefix frontend ci
```

### Step 3 — Configure Environment Files

> ⚠️ **Never overwrite existing private environment files with example files.**

| File | Purpose |
|------|---------|
| `backend/.env` | Flask app settings: `DATABASE_URL`, `SECRET_KEY`, `MFA_ENCRYPTION_KEY`, etc. |
| `.env.local` (root) | Neon-managed service values: storage keys, auth keys |
| `frontend/.env.local` | Public only: `VITE_API_BASE_URL=/api` |

```powershell
# Copy examples only on a fresh workstation:
Copy-Item backend\.env.example backend\.env
# Then fill in values manually
```

### Step 4 — Database Migrations

```powershell
.venv\Scripts\python.exe backend\migrate.py
```

### Step 5 — Build and Start

```powershell
# Build frontend bundle
npm run build

# Start the full stack (API + frontend dev server via npm start)
npm start
```

API opens at `http://127.0.0.1:5000`. For hot-reload frontend dev:

```powershell
# In a separate terminal:
cd frontend
npm run dev
```

### Step 6 (Optional) — Download ML Models

Required before starting the matching worker:

```powershell
.venv\Scripts\python.exe backend\download_models.py
```

Models are saved to `.runtime/models/` with pinned HuggingFace commit SHAs.

### Step 7 (Optional) — Start the Worker

```powershell
.venv\Scripts\python.exe backend\worker.py
# Or run once and exit:
.venv\Scripts\python.exe backend\worker.py --once
```

---

## 4. Production Deployment — Render (Backend)

### Render Configuration

| Setting | Value |
|---------|-------|
| Root Directory | `backend` |
| Build Command | `pip install -r requirements.txt` |
| Pre-deploy Command | `python migrate.py` |
| Start Command | `python serve.py` |
| Health Path | `/api/health` |

For Blueprint import: use `backend/render.yaml` as the Blueprint file path.

> If the plan has no pre-deploy hook, run `python migrate.py` manually before releasing.

### Environment Variables for Render

```env
# Database (from Neon dashboard)
DATABASE_URL=postgresql+psycopg://...           # Pooled connection
DATABASE_URL_UNPOOLED=postgresql+psycopg://...  # Direct (for migrations)

# Neon Object Storage (map from CLI variable names)
NEON_STORAGE_ACCESS_KEY_ID=...
NEON_STORAGE_SECRET_ACCESS_KEY=...
NEON_STORAGE_ENDPOINT=https://...
NEON_STORAGE_REGION=...

# Storage config
STORAGE_BACKEND=neon
STORAGE_BUCKET=assets

# Application secrets
SECRET_KEY=<long random string>
MFA_ENCRYPTION_KEY=<valid Fernet key>

# Production settings
APP_ENV=production
COOKIE_SECURE=true
API_HOST=0.0.0.0

# Redis (shared rate limiter)
RATE_LIMIT_STORAGE_URI=redis://...
```

### Neon CLI → Render Variable Mapping

The Neon CLI emits S3-compatible names with AWS prefixes. Map them:

| Neon CLI key (in `.env.local`) | Render key |
|-------------------------------|------------|
| `AWS_ACCESS_KEY_ID` | `NEON_STORAGE_ACCESS_KEY_ID` |
| `AWS_SECRET_ACCESS_KEY` | `NEON_STORAGE_SECRET_ACCESS_KEY` |
| `AWS_ENDPOINT_URL_S3` | `NEON_STORAGE_ENDPOINT` |
| `AWS_REGION` | `NEON_STORAGE_REGION` |

> ⚠️ These are Neon credentials — no AWS account is required or provisioned.

---

## 5. Production Deployment — Vercel (Frontend)

### Vercel Configuration

| Setting | Value |
|---------|-------|
| Root Directory | `frontend` |
| Install Command | `npm ci` |
| Build Command | `npm run build` |
| Output Directory | `dist` |

### Environment Variables for Vercel

```env
VITE_API_BASE_URL=/api
BACKEND_URL=https://YOUR-RENDER-SERVICE.onrender.com
# Optional: if FRONTEND_PROXY_SECRET is configured on Render
FRONTEND_PROXY_SECRET=...
```

> ⚠️ **Never put `DATABASE_URL`, storage keys, or any backend secrets in `VITE_*` variables.** The browser bundle must not contain secrets. The serverless proxy in `frontend/api/` reads `BACKEND_URL` server-side only.

---

## 6. Deploy Order

```
1. Test migrations on an isolated Neon branch
2. Apply reviewed migrations to the intended application Neon branch
3. Deploy Render with private environment settings → check /api/health
4. Provision approved officer accounts + complete MFA/recovery setup
5. Deploy Vercel (Root Directory: frontend) with BACKEND_URL pointing to Render
6. Start/configure worker, private scanner, model artifacts, shared Redis
7. Smoke test:
     ✓ Sign-in
     ✓ Complaint registration
     ✓ Authorized case access
     ✓ Rejected cross-bureau request (403)
     ✓ File upload quarantine → post-scan download
     ✓ Logout
```

---

## 7. Verification

```powershell
# Build
npm run build

# Backend tests
.venv\Scripts\python.exe -m pip install -r backend\requirements-test.txt
.venv\Scripts\python.exe -m pytest backend\tests -q

# Frontend E2E (Playwright)
Set-Location frontend
$env:PLAYWRIGHT_BROWSERS_PATH = Join-Path (Resolve-Path '..').Path '.runtime\playwright'
npx playwright install chromium
npm run test:e2e
```

CI runs these checks with a disposable local database and synthetic data.

---

## 8. What You Must Configure Yourself

The following are **not** provisioned by setup scripts or the GitHub workflow:

- [ ] Render environment variables (database, storage, secrets, Redis)
- [ ] Vercel environment variables (`BACKEND_URL`, proxy secret)
- [ ] GitHub branch protection rules
- [ ] Shared Redis availability
- [ ] Private attachment scanner (e.g., ClamAV) availability
- [ ] Production MFA/recovery readiness for privileged accounts
- [ ] Actual cloud-app URLs (no public Render/Vercel URL is published by scripts)

> ⚠️ **No real credentials or complaint data belong in seeds or documentation.** Demonstration passwords must never be seeded into a real-data environment.

---

## 9. Before Real-Data Deployment Checklist

- [ ] HTTPS enforced end-to-end
- [ ] Hardened production configuration (`APP_ENV=production`, `COOKIE_SECURE=true`)
- [ ] Privileged-user MFA enabled and recovery tested
- [ ] Session revocation working (logout, account disable)
- [ ] Attachment quarantine scanning verified (malware → denied download)
- [ ] Sensitive-data protection reviewed (no secrets in logs, no unrestricted complaint text)
- [ ] Monitoring configured (API availability, failed jobs, worker lag)
- [ ] Database backup tested and restoration procedure verified
- [ ] Incident ownership assigned
