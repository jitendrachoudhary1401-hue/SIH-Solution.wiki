# Database Schema

> All internal IDs are server-generated integers. All timestamps stored in **UTC with timezone information**. External AICTE identifiers stored separately with verification status.

---

## 1. Core Tables

### `bureau`

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `code` | String(20) UNIQUE | e.g., "PGRC", "RB" |
| `name` | String(150) | Display name |

---

### `user`

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `name` | String(120) | |
| `email` | String(180) UNIQUE | |
| `password_hash` | Text | Argon2id hash |
| `role` | String(30) | officer / lead / reviewer / admin / auditor / executive |
| `bureau_id` | FK → bureau | |
| `active` | Boolean | Disabled accounts can't login |
| `mfa_secret` | Text (encrypted) | Fernet-encrypted TOTP secret |
| `mfa_enabled` | Boolean | |
| `recovery_codes` | JSON | Hashed recovery codes |
| `last_totp_step` | BigInteger | Anti-replay for TOTP |

---

### `session`

| Column | Type | Notes |
|--------|------|-------|
| `id` | String(64) PK | Token digest (not the raw token) |
| `user_id` | FK → user | |
| `csrf` | String(64) | CSRF token |
| `expires_at` | DateTime(tz) | |
| `last_seen_at` | DateTime(tz) | Rolling activity timestamp |
| `authenticated_at` | DateTime(tz) | For step-up auth checks |

---

### `login_attempt`

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `key` | String(64) INDEX | IP or email key for rate limiting |
| `at` | DateTime(tz) | |

---

### `institution`

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `name` | String(200) | |
| `external_id` | String(60) UNIQUE | AICTE Permanent ID (nullable) |
| `verified` | Boolean | True = identity confirmed |
| `region` | String(80) | |
| `address` | String(300) | |

> ⚠️ Matching **requires** `verified = True`. Similar institution names alone do not constitute identity.

---

### `complaint`

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `reference` | String(40) UNIQUE | e.g., "OC-2026-000042" |
| `institution_id` | FK → institution INDEX | |
| `category` | String(80) INDEX | Fee refund / Admissions / Infrastructure / Faculty / Examination / Other |
| `description` | Text | Full complaint text (min 20 chars) |
| `issue_summary` | String(300) | Short summary |
| `complainant_type` | String(40) | student / faculty / other |
| `affected_person` | String(150) | |
| `submitter_name` | String(150) | |
| `representation_basis` | String(1000) | Basis for representation |
| `source_channel` | String(60) | e.g., "Officer recording", "CSS portal" |
| `source_reference` | String(150) | External case/reference number |
| `priority` | String(20) | low / normal / high / urgent |
| `status` | String(30) INDEX | received / under_review / awaiting_information / disposed |
| `bureau_id` | FK → bureau INDEX | Current handling bureau |
| `owner_id` | FK → user INDEX | Current accountable officer |
| `received_at` | DateTime(tz) INDEX | |
| `due_at` | DateTime(tz) INDEX | |
| `deadline_policy` | String(120) | Policy label (e.g., "Illustrative elapsed-time policy v1") |
| `deadline_revision` | Integer | Policy version for deduplication |
| `deadline_config` | JSON | Rule parameters |
| `paused_at` | DateTime(tz) | Non-null only with an explicit pause event |
| `next_action` | String(500) | Current expected next step |
| `version` | Integer | Optimistic concurrency counter |
| `content_revision` | Integer | Increments when description/category changes → triggers re-embedding |
| `matching_state` | String(30) | queued / processing / completed / failed / superseded |
| `matching_error` | String(300) | Safe operational error message (no complaint text) |
| `sensitivity` | String(30) | standard / restricted |
| `entered_at` | DateTime(tz) | When officer entered it |
| `prior_proceedings` | Text | Record of prior handling |
| `taxonomy_version` | String(40) | Category taxonomy version |

**Constraints:**
- `status IN ('received','under_review','awaiting_information','disposed')`
- `priority IN ('low','normal','high','urgent')`
- `version` column used as SQLAlchemy `__mapper_args__ = {"version_id_col": version}`

---

### `grant`

Explicit cross-bureau read access for reviewers.

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `user_id` | FK → user | |
| `complaint_id` | FK → complaint | |
| `valid_from` | DateTime(tz) | |
| `expires_at` | DateTime(tz) | Nullable = no expiry |
| `revoked_at` | DateTime(tz) | |
| `fields` | JSON | e.g., `["basic", "content"]` |
| `reason` | String(1000) | |

**Unique:** `(user_id, complaint_id)`

---

### `assignment`

History of case assignments.

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `complaint_id` | FK → complaint INDEX | |
| `bureau_id` | FK → bureau | |
| `owner_id` | FK → user | |
| `started_at` | DateTime(tz) | |
| `ended_at` | DateTime(tz) | Null = current assignment |
| `reason` | String(2000) | |

---

### `transfer`

Transfer ownership events.

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `complaint_id` | FK → complaint | |
| `from_owner_id` | FK → user | |
| `to_owner_id` | FK → user | |
| `actor_id` | FK → user | Who initiated the transfer |
| `reason` | String(2000) | |
| `created_at` | DateTime(tz) | |
| `acknowledged_at` | DateTime(tz) | Null = not yet acknowledged |

---

### `action_event`

Append-only audit log. **Cannot be edited or deleted through application controls.**

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `complaint_id` | FK → complaint INDEX (nullable) | |
| `actor_id` | FK → user (nullable) | Null for system events |
| `actor_name` | String(120) | Snapshot of actor name at event time |
| `bureau_id` | FK → bureau (nullable) | |
| `kind` | String(60) | created / transfer / status_change / remark / deadline_alert / overlap / etc. |
| `summary` | String(500) | Human-readable summary |
| `reason` | Text | Mandatory reason for the action |
| `changes` | JSON | Safe before/after field values |
| `outcome` | String(20) | succeeded / failed / denied |
| `severity` | String(20) | info / warning / error / critical |
| `created_at` | DateTime(tz) INDEX | |
| `request_id` | String(64) | Idempotency/tracing key |

---

### `attachment`

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `complaint_id` | FK → complaint | |
| `proceeding_id` | FK → proceeding (nullable) | |
| `filename` | String(200) | Original filename (sanitized) |
| `key` | String(80) UNIQUE | Storage key (not a public URL) |
| `storage_backend` | String(20) | "local" or "neon" |
| `storage_bucket` | String(100) | Neon bucket name |
| `media_type` | String(80) | MIME type (validated, not just extension) |
| `size` | Integer | Bytes |
| `checksum` | String(64) | SHA-256 |
| `sensitivity` | String(30) | standard / restricted |
| `scan_state` | String(30) | pending / clean / quarantined |
| `scan_checked_at` | DateTime(tz) | |
| `scan_detail` | String(300) | Scanner result detail |
| `created_at` | DateTime(tz) | |

---

### `notification`

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `user_id` | FK → user INDEX | |
| `complaint_id` | FK → complaint (nullable) | |
| `kind` | String(50) | overdue / due_soon / overlap / bottleneck / transfer / etc. |
| `message` | String(500) | |
| `dedup_key` | String(180) UNIQUE | Prevents duplicate alerts for same event |
| `created_at` | DateTime(tz) | |
| `read_at` | DateTime(tz) | |

---

### `job`

Matching job queue.

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `complaint_id` | FK → complaint | |
| `revision` | Integer | Expected `content_revision` |
| `dedup_key` | String(150) UNIQUE | Prevents duplicate jobs |
| `state` | String(20) INDEX | queued / running / completed / failed / superseded |
| `attempts` | Integer | Retry counter |
| `available_at` | DateTime(tz) | Earliest time worker should pick up |
| `lease_until` | DateTime(tz) | Worker lease expiry (15 min) |
| `error` | String(300) | Safe operational error message |

---

## 2. Matching Tables

### `embedding`

Persisted sentence embeddings for each complaint revision.

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `complaint_id` | FK → complaint | |
| `issue_id` | FK → complaint_issue (nullable) | |
| `revision` | Integer | `complaint.content_revision` at generation time |
| `model` | String(250) | HuggingFace model + commit SHA |
| `digest` | String(64) | SHA-256 of normalized complaint text |
| `vector` | JSON | List of 384 floats (L2-normalized) |
| `truncated` | Boolean | True if text exceeded tokenizer limit |

**Unique:** `(complaint_id, revision, model)`

> ⚠️ **Never mix embeddings from different model spaces.** Incompatible embeddings must be regenerated.

---

### `matching_run`

One record per complaint per matching run.

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `complaint_id` | FK → complaint | |
| `revision` | Integer | Complaint revision at run time |
| `bundle` | JSON | Full model config: embedding model/SHA, reranker model/SHA, weights, thresholds, top_k |
| `evidence` | JSON | eligible_count, retrieved_count, retrieved_ids, latency_ms (embedding/retrieval/reranking/total) |
| `created_at` | DateTime(tz) | |

---

### `pair`

Canonical complaint pair (ordered `case_a_id < case_b_id`).

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `case_a_id` | FK → complaint | Always the lower ID |
| `case_b_id` | FK → complaint | Always the higher ID |
| `run_id` | FK → matching_run | Most recent run |
| `evidence` | JSON | Full scoring evidence (cosine, CE logit, signals dict, hybrid H, shared_terms, explanation, revisions, truncated) |
| `band` | String(20) | high / uncertain / low |
| `version` | Integer | Increments on rescore |

**Unique:** `(case_a_id, case_b_id)`

---

### `pair_score`

Historical score snapshot per run (for evaluation and audit).

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `pair_id` | FK → pair | |
| `run_id` | FK → matching_run | |
| `evidence` | JSON | Same structure as `pair.evidence` |
| `created_at` | DateTime(tz) | |

---

### `review`

Human overlap review decisions (preserved independently of machine scores).

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `pair_id` | FK → pair | |
| `reviewer_id` | FK → user | |
| `decision` | String(20) | related / unrelated / pending |
| `reason` | Text | Mandatory |
| `created_at` | DateTime(tz) | |

---

## 3. SLA and Workflow Tables

### `sla_pause`

Authorized pause intervals.

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `complaint_id` | FK → complaint | |
| `start_at` | DateTime(tz) | Pause start |
| `end_at` | DateTime(tz) | Pause end (null = ongoing) |
| `reason` | String(1000) | Mandatory — status alone is never sufficient |
| `actor_id` | FK → user | Who recorded the pause |

---

### `idempotency`

Request idempotency tracking.

| Column | Type | Notes |
|--------|------|-------|
| `id` | Integer PK | |
| `key` | String(180) UNIQUE | `actor_id:operation:idempotency_key` |
| `response_code` | Integer | |
| `response_body` | JSON | |
| `created_at` | DateTime(tz) | |

---

### Workflow Tables (from `workflow.py`)

| Table | Purpose |
|-------|---------|
| `proceeding` | External-authority proceeding linked to a case |
| `proceeding_record` | Notices, responses, reports, decisions (kinds: records_request, response, notice, meeting, observation, recommendation, decision, report, service, addendum, conflict, recusal) |
| `appointment` | Committee member appointments with validity |
| `case_conflict` | Recorded conflict/recusal for case participants |
| `milestone_policy` | Versioned milestone clock policies |
| `milestone` | Independent milestone clocks per proceeding |
| `compliance_item` | Items requiring compliance verification |
| `compliance_submission` | Evidence submitted by respondent |
| `compliance_verification` | Verifier's accept/reject decision |
| `dispatch_packet` | Generated case packet for dispatch |
| `complaint_issue` | Normalized issue-level records (for identity separation schema) |

---

## 4. Database Invariants

| Invariant | Enforcement |
|-----------|------------|
| Orphan prevention | Foreign keys on all relationships |
| Unique complaint reference | `UNIQUE` on `complaint.reference` |
| Unique institution external ID | `UNIQUE` on `institution.external_id` |
| Single accountable owner | `complaint.bureau_id` + `complaint.owner_id` always set |
| Ordered candidate pairs | `pair.case_a_id < pair.case_b_id` enforced by application |
| Unique pairs | `UNIQUE(case_a_id, case_b_id)` on `pair` |
| Append-only audit | Application-level only (DB admin is a separate trust boundary) |
| Optimistic concurrency | `complaint.version` used as `version_id_col` |
| Job deduplication | `UNIQUE` on `job.dedup_key` |
| Notification deduplication | `UNIQUE` on `notification.dedup_key` |
| Embedding uniqueness per model | `UNIQUE(complaint_id, revision, model)` on `embedding` |

---

## 5. Index Strategy

| Index | Columns | Reason |
|-------|---------|--------|
| institution_id on complaint | `complaint.institution_id` | Institution history queries |
| status on complaint | `complaint.status` | Filtered case lists |
| bureau_id on complaint | `complaint.bureau_id` | Bureau dashboard queries |
| owner_id on complaint | `complaint.owner_id` | Officer workload queries |
| received_at on complaint | `complaint.received_at` | Date-range filters |
| due_at on complaint | `complaint.due_at` | SLA/deadline queries |
| category on complaint | `complaint.category` | Category filter |
| created_at on action_event | `action_event.created_at` | Event history ordering |
| complaint_id on action_event | `action_event.complaint_id` | Case history |
| user_id on notification | `notification.user_id` | Per-officer notification inbox |
| state on job | `job.state` | Worker job queue |
| key on login_attempt | `login_attempt.key` | Rate limiting lookups |

> Verify query plans with the actual dataset before adding further indexes.
