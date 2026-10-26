# Architecture

> **Version:** 1.1 | **Date:** 26 October 2026 | **Status:** Target implementation design

OneCase uses a **modular Flask backend**, a **React TypeScript frontend**, **PostgreSQL** (via Neon), **private document storage** (Neon Object Storage), and a **background worker** process.

---

## 1. High-Level Architecture

```
Authorized officer browser
          │
          │ HTTPS · same-origin API · secure HttpOnly session cookie
          ▼
  React Application  (Vercel)
  /api proxy
          │
          ▼
  Flask API  (Render)
  ┌─ Authentication & scope checks ─────────────────────────────────┐
  │                                                                  │
  │  Case / Institution     Overlap review      Dashboard / Audit    │
  │  services               services            query services       │
  │                                                                  │
  └──────────────────────────────┬───────────────────────────────────┘
                                 │
                          PostgreSQL (Neon)
                   domain data + events + jobs + embeddings
                                 │
                         Python Worker Process
                  matching · SLA · escalation · alerts · scans

  Flask API ←── authorized document access ──→ Neon Object Storage
```

> The browser **never** connects directly to PostgreSQL or receives private storage credentials. The matching module is a **backend Python module**, not a separate public AI service.

---

## 2. Component Responsibilities

| Component | File(s) | Main Responsibility |
|-----------|---------|---------------------|
| **Frontend** | `frontend/src/` | Officer sign-in, dashboard, complaint forms, institution history, overlap comparison, transfers, action logs |
| **Authentication module** | `backend/app/auth.py` | Validate credentials, maintain sessions, resolve effective permissions |
| **Authorization policy** | `backend/app/auth.py` | Enforce bureau/case/field scope before reads, writes, counts, and document delivery |
| **Complaint service** | `backend/app/api.py` | Register complaints, validate transitions, assign officers, record actions |
| **Institution service** | `backend/app/api.py` | Resolve institution records and verified AICTE identifiers |
| **Transfer service** | `backend/app/api.py` | Change current owner atomically, preserve transfer history |
| **Matching module** | `backend/app/matching.py` | Normalize text, embed (Sentence Transformers), retrieve cosine top-k, Cross-Encoder rerank, hybrid-score, triage |
| **Review service** | `backend/app/api.py` | Save human related/unrelated decision without merging original complaints |
| **Deadline worker** | `backend/app/jobs.py` | Calculate SLA dates, evaluate escalation rules, create persistent alerts |
| **Queue/bottleneck module** | `backend/app/jobs.py` | Sort urgent work, flag long assignment waits, repeated transfers, overdue backlog |
| **Query services** | `backend/app/api.py` | Calculate scoped dashboard counts, retrieve ordered history |
| **SLA calculation** | `backend/app/sla.py` | Business/elapsed-time deadline arithmetic with calendar, holidays, pauses |
| **Private storage** | `backend/app/storage.py`, `backend/app/documents.py` | Store attachments outside public web paths; quarantine scanning |
| **Workflow service** | `backend/app/workflow.py` | Proceedings, compliance verification, dispatch packets, milestones |
| **Background worker** | `backend/worker.py` | `tick()` → `monitor()` → `scan_pending()` every 2–30s |
| **Administration** | `backend/app/administration.py` | User provisioning, role management, account operations |

---

## 3. Data Model

All internal identifiers are server-generated. External AICTE identifiers are stored separately with verification status. All timestamps stored in **UTC with timezone information**.

### Core Tables

| Entity | Key Fields |
|--------|-----------|
| `bureau` | `id`, `code`, `name` |
| `user` | `id`, `name`, `email`, `password_hash`, `role`, `bureau_id`, `active`, `mfa_enabled` |
| `session` | `id` (token digest), `user_id`, `csrf`, `expires_at`, `last_seen_at` |
| `login_attempt` | `key`, `at` — rate limit tracking |
| `institution` | `id`, `name`, `external_id` (AICTE Permanent ID), `verified`, `region`, `address` |
| `complaint` | `id`, `reference`, `institution_id`, `category`, `description`, `priority`, `status`, `bureau_id`, `owner_id`, `received_at`, `due_at`, `version`, `content_revision`, `matching_state` |
| `grant` | `user_id`, `complaint_id`, `fields`, `expires_at` — explicit cross-bureau read grants |
| `assignment` | `complaint_id`, `bureau_id`, `owner_id`, `started_at`, `ended_at`, `reason` |
| `transfer` | `complaint_id`, `from_owner_id`, `to_owner_id`, `actor_id`, `reason`, `acknowledged_at` |
| `action_event` | `complaint_id`, `actor_id`, `actor_name`, `kind`, `summary`, `reason`, `changes` (JSON), `outcome`, `severity`, `created_at` |
| `attachment` | `complaint_id`, `filename`, `key`, `storage_backend`, `media_type`, `size`, `checksum`, `scan_state` |
| `notification` | `user_id`, `complaint_id`, `kind`, `message`, `dedup_key`, `read_at` |
| `job` | `complaint_id`, `revision`, `dedup_key`, `state`, `attempts`, `lease_until`, `error` |

### Matching Tables

| Entity | Key Fields |
|--------|-----------|
| `embedding` | `complaint_id`, `revision`, `model` (SHA), `digest`, `vector` (JSON float list), `truncated` |
| `matching_run` | `complaint_id`, `revision`, `bundle` (JSON config), `evidence` (JSON metrics + latency) |
| `pair` | `case_a_id`, `case_b_id` (ordered `a < b`), `run_id`, `evidence` (JSON), `band`, `version` |
| `pair_score` | `pair_id`, `run_id`, `evidence` (JSON) — historical score snapshots |
| `review` | `pair_id`, `reviewer_id`, `decision`, `reason`, `created_at` — human decisions |

### Workflow Tables

| Entity | Key Fields |
|--------|-----------|
| `proceeding` | Case-bound external authority records |
| `proceeding_record` | Notices, responses, reports, decisions |
| `milestone` | Milestone clocks with independent SLA tracking |
| `compliance_item` | Compliance verification items |
| `complaint_issue` | Normalized issue-level records for identity separation |
| `sla_pause` | Authorized pause intervals with reasons |

---

## 4. Database Invariants

- Foreign keys prevent orphaned complaints, actions, and attachments
- Complaint `reference` is unique; a verified external institution ID cannot identify two canonical institutions
- Each complaint has **one** current `bureau_id` and `owner_id`
- Candidate pairs use `case_a_id < case_b_id` with a unique pair constraint
- `action_event` rows are append-only through application permissions
- `version` column on `Complaint` implements optimistic concurrency — stale writes get a `409 Conflict`
- `dedup_key` constraints on `job` and `notification` enforce idempotency

---

## 5. Transaction Boundaries

### Register Complaint
```
BEGIN TRANSACTION
  validate institution (verified), validate owner (active, correct bureau)
  INSERT complaint (status=received, reference=<generated>)
  INSERT assignment (started_at=now)
  INSERT action_event (kind=created)
  INSERT job (state=queued, dedup_key=complaint:<id>:<revision>)
COMMIT
→ return 201 with reference
→ worker picks up job asynchronously
```

### Transfer Complaint
```
BEGIN TRANSACTION
  SELECT complaint FOR UPDATE → check version, check active
  validate recipient (active officer in target bureau)
  UPDATE assignment (ended_at=now) for current assignment
  INSERT assignment (new owner, started_at=now)
  UPDATE complaint (bureau_id, owner_id, version+=1)
  INSERT transfer record
  INSERT action_event (kind=transfer)
  INSERT notification (deduplicated)
COMMIT
→ recipient queue updated immediately
```

### Review Overlap Pair
```
BEGIN TRANSACTION
  check reviewer access to BOTH complaints in pair
  INSERT review (decision, reason, reviewer_id, created_at)
  INSERT action_event
COMMIT
→ original complaints remain UNCHANGED
```

### Background Matching
```
SELECT job FOR UPDATE SKIP LOCKED → lease for 15 minutes
  run process() [can be slow — CPU inference]
  expire_all → recheck ALL complaint revisions
  if any revision changed → rollback → return "superseded"
  INSERT matching_run, pair, pair_score
  UPDATE complaint.matching_state = "completed"
COMMIT
```

---

## 6. API Boundaries

All routes are OneCase endpoints, not official AICTE integrations.

| Method | Path | Handler File | Responsibility |
|--------|------|-------------|----------------|
| `POST` | `/api/auth/login` | `api.py` | Authenticate provisioned officer |
| `GET` | `/api/auth/me` | `api.py` | Return officer and effective scope |
| `POST` | `/api/auth/logout` | `api.py` | Revoke session |
| `GET` | `/api/institutions` | `api.py` | Scoped institution search |
| `GET` | `/api/institutions/{id}/complaints` | `api.py` | Authorized institution complaint history |
| `GET` | `/api/complaints` | `api.py` | Filtered, paginated case list |
| `POST` | `/api/complaints` | `api.py` | Register complaint |
| `GET` | `/api/complaints/{id}` | `api.py` | Retrieve permitted case fields |
| `PATCH` | `/api/complaints/{id}` | `api.py` | Update permitted fields with version check |
| `POST` | `/api/complaints/{id}/status` | `api.py` | Controlled status transition |
| `POST` | `/api/complaints/{id}/actions` | `api.py` | Record authorized remark/action |
| `POST` | `/api/complaints/{id}/transfer` | `api.py` | Transfer current ownership |
| `POST` | `/api/transfers/{id}/acknowledge` | `api.py` | Record receiving officer acknowledgement |
| `GET` | `/api/overlaps` | `api.py` | List permitted candidate pairs |
| `POST` | `/api/overlaps/{id}/review` | `api.py` | Record reasoned review decision |
| `GET` | `/api/dashboard/summary` | `api.py` | Scoped metrics and trend buckets |
| `GET` | `/api/notifications` | `api.py` | Current officer alerts |
| `PATCH` | `/api/notifications/{id}` | `api.py` | Save read/acknowledged state |
| `GET` | `/api/complaints/{id}/actions` | `api.py` | Case action history |
| `GET` | `/api/audit-logs` | `api.py` | Separately authorized audit scope |
| `POST` | `/api/complaints/{id}/attachments` | `api.py` | Validate and store evidence |
| `GET` | `/api/attachments/{id}/download` | `api.py` | Recheck access and deliver permitted file |
| `GET/POST` | `/api/complaints/{id}/proceedings` | `workflow.py` | Case-bound proceeding records |
| `GET/POST` | `/api/complaints/{id}/milestones` | `workflow.py` | Milestone clock management |

**Response conventions:**
- `401` — missing/expired session
- `403` — forbidden (access denied)
- `409` — stale version conflict
- `422` — validation error
- List responses: `{ items, nextCursor, asOf, filters }`

---

## 7. Security and Operational Boundary

- Authorization runs **before** aggregation and serialization — never rely on UI hiding
- A reviewer must have access to **both** complaints before comparison details are returned
- Field minimization — sensitive fields excluded from responses unless the permission includes them
- Upload validation — media type checked, size limited, quarantine scan before download allowed
- Session revocation — logout invalidates server-side session record
- Log actor/action/outcome — never log credentials or unrestricted document contents
- Health monitoring — API availability, failed jobs, worker lag, failed deadline scans

---

## 8. Consistency Checks

Scenarios that must be tested:

- Transfer rollback under concurrent officer updates (optimistic concurrency `409`)
- Repeated job delivery (idempotent job processing)
- Expired sessions (401 redirect)
- Unauthorized cross-bureau reads (403)
- Stale matching inputs (superseded state, no stale results persisted)
- Counts after disposal and reopening reconcile with PRD definitions
