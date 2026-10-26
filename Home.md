# OneCase — SIH Solution Wiki

> **OneCase** is an officer-facing platform for monitoring institution-related complaint cases across AICTE bureaus and cells. Built for Smart India Hackathon — Problem Statement **SIH26264**.

---

## 🗂️ Wiki Pages

| Page | Description |
|------|-------------|
| [Project Overview](Project-Overview) | Product purpose, goals, scope, and business rules |
| [Architecture](Architecture) | System design, component responsibilities, data model, API boundaries |
| [Tech Stack](Tech-Stack) | Technologies, libraries, configuration inventory |
| [Workflow](Workflow) | End-to-end complaint lifecycle and all user journeys |
| [Algorithm — Hybrid Semantic Matching](Algorithm) | Matching pipeline: embeddings, reranking, hybrid scoring, triage |
| [UI/UX Design](UI-UX-Design) | Screens, information architecture, visual system |
| [Users and Roles](Users-and-Roles) | Stakeholders, 8 application roles, permission matrix |
| [Security](Security) | Threat model, authentication, authorization, security controls |
| [Setup and Deployment](Setup-and-Deployment) | Local dev, Vercel + Render + Neon deployment guide |
| [API Reference](API-Reference) | Full REST API endpoint reference |
| [Database Schema](Database-Schema) | All entities, fields, invariants, and index strategy |
| [Testing and Verification](Testing-and-Verification) | Unit, integration, E2E, and algorithm evaluation |

---

## 🚀 Quick Start (Local)

```powershell
# 1. Create Python virtual environment
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r backend\requirements.txt

# 2. Install Node dependencies
npm ci
npm --prefix frontend ci

# 3. Build the frontend
npm run build

# 4. Run database migrations
.venv\Scripts\python.exe backend\migrate.py

# 5. Start the full stack
npm start
```

The API + app runs at `http://127.0.0.1:5000`. For frontend hot-reload, run `npm run dev` inside the `frontend/` folder in a separate terminal.

---

## 📦 Deployment Architecture

```
Browser
  │
  ▼
Vercel (React/Vite frontend)
  │  same-origin /api proxy
  ▼
Render (Flask API)
  ├─── Neon Postgres (database)
  ├─── Neon Object Storage (private evidence files)
  └─── Redis (shared rate limiter)

Separate Worker Process
  └─── Matching · Alerts · SLA scans · Quarantine
```

| Component | Platform | Root Directory |
|-----------|----------|----------------|
| Frontend (React + Vite + TypeScript) | **Vercel** | `frontend` |
| API (Flask + SQLAlchemy) | **Render** | `backend` |
| Database | **Neon Postgres** | — |
| Private file storage | **Neon Object Storage** | — |

---

## ⚡ Key Features

- **Multi-bureau complaint coordination** across AICTE bureaus (RB, PGRC, etc.)
- **Hybrid Semantic Complaint Matching** — Sentence Transformers + Cross-Encoder reranking + structured hybrid scoring
- **Controlled status lifecycle** (`received → under_review → awaiting_information → disposed`) with full audit history
- **Atomic case transfers** with ownership chain preserved
- **SLA deadline monitoring** with configurable calendar rules and escalation alerts
- **8-role RBAC** with fine-grained bureau/case/field scope
- **Private evidence storage** — attachments delivered only after authorization
- **Real-time dashboard** — KPI cards, trend charts, priority queues, bottleneck flags

---

## 📋 Project Info

| Field | Value |
|-------|-------|
| Version | 1.1 |
| Date | 26 October 2026 |
| Problem Statement | SIH26264 |
| Frontend | React + TypeScript + Vite |
| Backend | Python + Flask + SQLAlchemy |
| Database | PostgreSQL (Neon) |
| Storage | Neon S3-compatible Object Storage |
