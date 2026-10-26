# API Reference

> All routes are OneCase endpoints — not official AICTE integrations. All timestamps use ISO 8601. All state-changing requests require a CSRF token.

---

## Authentication Headers

| Header | Required On |
|--------|------------|
| `Cookie: session=<token>` | All authenticated requests (set by server) |
| `X-CSRF-Token: <csrf>` | All `POST`, `PATCH`, `PUT`, `DELETE` requests |

---

## Authentication Endpoints

### `POST /api/auth/login`

Authenticate a provisioned officer.

**Request Body:**
```json
{
  "email": "officer@aicte.gov.in",
  "password": "...",
  "verification_code": ""
}
```

**Responses:**
| Code | Meaning |
|------|---------|
| `200` | Session created; sets `HttpOnly` cookie |
| `401` | Invalid credentials (generic message) |
| `429` | Rate limit exceeded |

---

### `GET /api/auth/me`

Return officer identity and effective scope.

**Response:**
```json
{
  "id": 1,
  "name": "Officer Name",
  "email": "officer@aicte.gov.in",
  "role": "officer",
  "bureau": { "id": 1, "code": "PGRC", "name": "Public Grievance Redressal Cell" },
  "mfa_enabled": false,
  "capabilities": ["register_complaint", "transfer", ...]
}
```

---

### `POST /api/auth/logout`

Revoke session. Returns `204`.

---

## Institution Endpoints

### `GET /api/institutions`

Scoped institution search.

**Query params:** `q` (name/ID search), `verified` (bool), `region`

**Response:** `{ "items": [...], "nextCursor": "...", "asOf": "..." }`

---

### `GET /api/institutions/{id}`

Institution detail with verification status.

---

### `GET /api/institutions/{id}/complaints`

Authorized complaint history for an institution across bureaus.

**Query params:** `status`, `bureau_id`, `limit`, `cursor`

---

## Complaint Endpoints

### `GET /api/complaints`

Filtered, paginated case list.

**Query params:** `status`, `bureau_id`, `institution_id`, `category`, `priority`, `q` (search), `limit`, `cursor`, `sort`

**Response:** `{ "items": [...], "nextCursor": "...", "total": null, "asOf": "..." }`

> `total` is only included when actually calculated — not always present.

---

### `POST /api/complaints`

Register a new complaint.

**Request Body:**
```json
{
  "institution_id": 1,
  "owner_id": 5,
  "category": "Fee refund",
  "description": "...",
  "priority": "normal",
  "received_at": "2026-10-20T09:00:00+05:30",
  "due_at": null,
  "deadline_reason": "",
  "deadline_rule": "none",
  "next_action": "Review the complaint",
  "issue_summary": "",
  "complainant_type": "student",
  "affected_person": "",
  "submitter_name": "",
  "representation_basis": "",
  "source_channel": "Officer recording",
  "source_reference": "",
  "prior_proceedings": "",
  "sensitivity": "standard"
}
```

**Response:** `201` with `{ "id": ..., "reference": "OC-2026-...", ... }`

---

### `GET /api/complaints/{id}`

Retrieve permitted case fields.

**Response includes:** reference, institution, category, description, status, priority, bureau, owner, received_at, due_at, deadline_policy, next_action, matching_state, version, sensitivity (if permitted)

---

### `PATCH /api/complaints/{id}`

Update permitted ordinary fields with version check.

**Request Body:**
```json
{
  "version": 3,
  "reason": "...",
  "next_action": "...",
  "priority": "high"
}
```

Returns `409` if `version` is stale.

---

### `POST /api/complaints/{id}/status`

Controlled status transition.

**Request Body:**
```json
{
  "version": 3,
  "reason": "Examination complete",
  "status": "disposed",
  "communication": "",
  "external_continues": false
}
```

| From | To | Allowed |
|------|----|---------|
| `received` | `under_review` | ✓ |
| `received` | `disposed` | ✓ |
| `under_review` | `awaiting_information` | ✓ |
| `awaiting_information` | `under_review` | ✓ |
| `under_review` | `disposed` | ✓ |
| `awaiting_information` | `disposed` | ✓ |
| `disposed` | `under_review` | ✓ (reopen) |

Invalid transitions → `422`.

---

### `POST /api/complaints/{id}/actions`

Record an authorized remark or action event.

**Request Body:**
```json
{
  "version": 3,
  "reason": "Contacted institution for clarification",
  "kind": "remark",
  "next_action": "Await institution response",
  "next_action_due": "2026-11-01T17:00:00+05:30"
}
```

---

### `POST /api/complaints/{id}/transfer`

Transfer current ownership.

**Request Body:**
```json
{
  "version": 3,
  "reason": "Complaint falls under RB jurisdiction",
  "to_bureau_id": 2,
  "to_owner_id": 8
}
```

Returns `409` on stale version. Returns `422` if recipient is invalid.

---

### `POST /api/transfers/{id}/acknowledge`

Record receiving officer acknowledgement.

**Request Body:**
```json
{
  "version": 3,
  "reason": "Case received and reviewed"
}
```

---

### `GET /api/complaints/{id}/actions`

Case action history (append-only event log).

**Response:** `{ "items": [{ "id", "kind", "actor_name", "summary", "reason", "changes", "outcome", "severity", "created_at" }] }`

---

## Attachment Endpoints

### `POST /api/complaints/{id}/attachments`

Validate and store evidence. Multipart form data.

**Form fields:** `file` (binary), `sensitivity` (optional)

**States:** File enters `scan_state = "pending"` — download blocked until scanned clean.

---

### `GET /api/attachments/{id}/download`

Recheck access authorization and deliver file.

Returns `403` if `scan_state != "clean"` or if officer lacks access.

---

## Overlap Endpoints

### `GET /api/overlaps`

List permitted candidate pairs awaiting review.

**Query params:** `band` (high/uncertain/low), `status` (pending/related/unrelated), `bureau_id`, `limit`, `cursor`

**Response:**
```json
{
  "items": [{
    "id": 42,
    "case_a": { "id": 10, "reference": "OC-...", "category": "Fee refund", ... },
    "case_b": { "id": 15, "reference": "OC-...", "category": "Fee refund", ... },
    "band": "high",
    "hybrid_score": 0.91,
    "review_status": "pending",
    "evidence": { ... }
  }]
}
```

---

### `POST /api/overlaps/{id}/review`

Record a reasoned review decision.

**Request Body:**
```json
{
  "decision": "related",
  "reason": "Both complaints describe the same fee refund issue for the same batch of students in 2026."
}
```

`decision` must be one of: `"related"`, `"unrelated"`, `"pending"`.

Requires reviewer access to **both** complaints in the pair. Returns `403` otherwise.

---

## Dashboard Endpoint

### `GET /api/dashboard/summary`

Scoped metrics and trend buckets.

**Query params:** `bureau_id`, `institution_id`, `region`, `category`, `from` (date), `to` (date)

**Response:**
```json
{
  "total_complaints": 142,
  "active_complaints": 98,
  "overdue_complaints": 12,
  "pending_overlap_pairs": 5,
  "received_series": [
    { "week": "2026-10-06", "count": 8 },
    ...
  ],
  "disposal_series": [
    { "week": "2026-10-06", "count": 3 },
    ...
  ],
  "asOf": "2026-10-27T01:00:00Z",
  "filters_applied": { ... }
}
```

---

## Notification Endpoints

### `GET /api/notifications`

Current officer alerts.

**Response:**
```json
{
  "items": [{
    "id": 1,
    "kind": "overdue",
    "message": "OC-2026-001: overdue. Illustrative elapsed-time policy v1.",
    "complaint_id": 10,
    "created_at": "...",
    "read_at": null
  }]
}
```

---

### `PATCH /api/notifications/{id}`

Save read/acknowledged state.

```json
{ "read": true }
```

---

## Audit Endpoint

### `GET /api/audit-logs`

Separately authorized audit scope.

**Query params:** `case_id`, `institution_id`, `actor_id`, `bureau_id`, `kind`, `outcome`, `severity`, `from`, `to`, `cursor`, `limit`

---

## Administration Endpoints

### `POST /api/admin/users`

Provision a new officer account (admin only).

### `PATCH /api/admin/users/{id}`

Update account (role, bureau, active state).

### `POST /api/admin/users/{id}/reset-sessions`

Revoke all sessions for a user.

---

## Response Conventions

| Code | Meaning |
|------|---------|
| `200` | Success with body |
| `201` | Created |
| `204` | Success, no body |
| `401` | Missing or expired session |
| `403` | Forbidden (access denied) |
| `404` | Resource not found (or not visible to this officer) |
| `409` | Stale version conflict |
| `422` | Validation error |
| `429` | Rate limit exceeded |
| `500` | Server error |

**List responses always include:** `items` array, `nextCursor` (null if no more), `asOf` timestamp, applied filters.

**Error responses:**
```json
{
  "error": "Validation error",
  "details": [
    { "field": "description", "message": "Minimum 20 characters required" }
  ]
}
```

> ⚠️ Avoid leaking resource existence in restricted lookups — a 404 vs 403 distinction can leak information. OneCase returns 403 consistently for resources the officer has no access to.
