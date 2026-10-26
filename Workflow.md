# Workflow

> **Version:** 1.1 | **Date:** 26 October 2026 | Every workflow uses the same complaint, institution, user, and event identifiers. UI success always follows committed backend state.

---

## 1. Main Journey Overview

```
Officer signs in
  → searches / selects institution
  → registers complaint with accountable owner
  → system saves case + enqueues matching job
  → background worker runs Hybrid Semantic Matching
  → authorized reviewer compares candidate cases
  → officer records action or transfers responsibility
  → system monitors deadlines and notifies responsible users
  → authorized officer disposes case with reason
  → dashboard and action history reflect committed state
```

---

## 2. Sign-In

**Actor:** Provisioned officer

| Step | Detail |
|------|--------|
| 1 | Officer submits email + password |
| 2 | Server validates credentials (constant-time), account status, rate limits |
| 3 | Server creates rotated, expiring session; returns authorized identity/scope |
| 4 | Browser loads permitted workspace and dashboard |
| 5 | Logout revokes server-side session + clears identity-specific client cache |

**Failure behavior:**
- Generic failure message (never reveals whether account exists)
- Expired session → redirect to login; safe draft state may be preserved (never credentials)
- Session expiry mid-form: user is redirected, not silently logged out mid-submission

---

## 3. Institution Selection and Complaint Registration

**Actor:** Authorized bureau officer

```
1. Search institution: name | internal ID | AICTE Permanent ID
2. Select canonical record → inspect visible complaint history
3. If identity uncertain → route for authorized verification
   (Do NOT link institutions on similar names alone)
4. Enter: category, description, receipt date, priority,
          accountable bureau/officer, next action
   (Add due date only under an identified rule or authorized decision)
5. Upload evidence via validated private attachment flow
6. Submit → server validates: scope, fields, institution, owner, idempotency key
7. Transaction creates:
     complaint (status=received, unique reference)
     assignment (started_at=now)
     action_event (kind=created)
     job (matching, queued)
8. Display saved detail + matching-processing state
   Invalidate relevant dashboard/list queries
```

**Failure behavior:**
- Validation errors leave no partial complaint
- Repeated submission with same idempotency key returns the original result
- Matching failure does NOT roll back the saved complaint — worker exposes retry/failure state

---

## 4. Complaint Lifecycle

### Status Transition Table

| From | To | Required Condition |
|------|----|--------------------|
| `received` | `under_review` | Authorized officer starts examination |
| `received` | `disposed` | Authorized disposal with recorded reason |
| `under_review` | `awaiting_information` | Information request recorded + next action |
| `awaiting_information` | `under_review` | Information received or reason to resume |
| `under_review` | `disposed` | Authorized disposal with reason + supporting action |
| `awaiting_information` | `disposed` | Authorized reasoned disposal — no silent timeout closure |
| `disposed` | `under_review` | Authorized reopening with mandatory reason |

**Rules:**
- Registration always creates `received` — arbitrary status edits are forbidden
- `received`, `under_review`, `awaiting_information` are all **active** states
- `awaiting_information` does NOT pause the SLA clock automatically
- A **transfer does not change status**

---

## 5. Possible Overlap and Human Decision

**Actors:** Background matching worker, authorized cross-bureau reviewer

```
Worker:
  1. Normalize text + structured fields
  2. Resolve verified institution identity → select same-institution candidates
  3. Sentence Transformer embedding (all-MiniLM-L6-v2)
  4. Cosine top-k retrieval (k=20)
  5. Cross-Encoder pair reranking (ms-marco-MiniLM-L6-v2)
  6. Hybrid scoring: H = 0.35·sem + 0.55·reranker + 0.10·category
  7. Triage: high (H≥0.72) | uncertain (H≥0.45) | low (H<0.45)
  8. Persist run evidence, scores, versions, input revisions
  9. High/uncertain → authorized reviewers notified

Reviewer:
  1. Opens side-by-side comparison:
       institution | issue | dates | bureau | owner | current actions
       matching evidence | hybrid score | triage band
  2. Chooses: "related" | "unrelated" | leave "pending"
  3. Supplies a mandatory reason
  4. Backend checks access to BOTH complaints
  5. Saves decision as immutable Review record
  6. Both original complaints and ownership remain SEPARATE
```

**Critical constraints:**
- Recalculation NEVER erases earlier decisions
- A materially revised complaint may require a separately recorded re-review
- Suggestions are **not findings of misconduct** — they must not trigger automatic disposal or merging

---

## 6. Assignment and Transfer

**Actor:** Authorized bureau lead or officer with transfer permission

```
1. Select active receiving bureau + eligible accountable officer
2. Enter reason; review current owner and status
3. Submit with expected complaint version (optimistic concurrency)
4. Server checks: scope, recipient eligibility (active officer in target bureau), version freshness

One atomic transaction:
  - Close current assignment (ended_at=now)
  - Create new assignment (new owner, started_at=now)
  - UPDATE complaint.bureau_id, complaint.owner_id
  - INSERT transfer record (from/to/actor/reason)
  - INSERT action_event (kind=transfer)
  - INSERT notification (dedup_key unique)
COMMIT

5. Recipient queue shows case immediately after commit
6. Sender sees transfer receipt; continued access follows explicit permission policy
7. Recipient acknowledgement recorded separately with timestamp + actor
```

**Failure behavior:**
- Version conflict (`409`) → reload and review new state before resubmitting
- Notification delivery failure → ownership remains valid; delivery job retries
- No intermediate state with no accountable owner is ever possible

---

## 7. Action and Evidence Recording

```
1. Authorized officer opens case → chooses permitted action type
2. Enters: action summary, required reason/remark, next action/date
3. Server validates: current version, permissions
4. Atomic save:
     action_event (actor, timestamp server-generated)
     allowed case field changes
5. New event appears in case history + recent dashboard activity
```

**Evidence:**
- Attachments available only after validation (media type, size, quarantine scan)
- Download rechecks case + document authorization
- Corrections are new events referencing the earlier one
- Successful historical actions cannot be rewritten through the UI

---

## 8. Deadline Monitoring

```
Authorized policy defines:
  origin | timezone | elapsed or business-hour mode
  working intervals | holidays | permitted pauses
  warning window | escalation recipients

Worker runs monitor() on every cycle:
  1. Load all active complaints with valid deadlines
  2. At warning threshold → create approaching-deadline alert (deduplicated)
  3. After due timestamp → create overdue/escalation event
  4. Persist alerts + acknowledgement state
  5. Show worker freshness on monitoring views
  6. Disposal stops future active-case alerts
  7. Deadline change supersedes obsolete alerts
```

**Important rules:**
- Reopening does NOT automatically grant a new deadline
- Missing due dates display "Deadline not set" — never counted as overdue
- Demo rules are **labelled illustrative** — no official AICTE SLA durations are invented

### Work Queue Sorting

```
Priority order (descending):
  1. Urgency band: overdue → due_soon → on_track
  2. Assigned priority: urgent → high → normal → low
  3. Earliest valid due date (missing dates last)
  4. Oldest receipt date
  5. Stable case ID
```

### Bottleneck Flags

| Rule | Threshold | Recipient |
|------|-----------|-----------|
| Repeated transfers | ≥ 3 in 30 days | Current owner |
| Transfer unacknowledged | > 48 hours | Current owner |
| Bureau overdue backlog | ≥ 50% overdue, min 5 active | Bureau lead |

Flags are **operational signals**, not findings of fault — they do not change ownership or close cases.

---

## 9. Dashboard and Action History

```
1. Apply authorized filters:
     bureau | institution | region | category | date period
2. Server calculates KPI cards and chart series (PRD metric definitions)
3. Card click → case/pair list with identical criteria
4. Detail links → only permitted records
5. Event expansion → safe actor/reason/change fields only
6. Show: loading | empty | stale | forbidden | retry states explicitly
```

**Dashboard KPI Cards:**
1. Total complaints (receipt-cohort filtered)
2. Active complaints (not disposed)
3. Overdue complaints (active + due_at < now)
4. Potential overlap pairs awaiting review (counted as **pairs**, not complaints)

---

## 10. End-to-End Acceptance Scenario

Used to validate the complete system:

```
Setup synthetic Institution A:
  - Complaint 1 (PGRC): fee refund issue
  - Complaint 2 (RB):   same issue, different wording
  - Complaint 3 (RB):   unrelated laboratory issue (same institution)

Flow:
  1. Register all three complaints
  2. Wait for matching worker to complete
  3. Evaluate overlap suggestions: C1-C2 should score high, C1-C3 low
  4. Record human decisions (related for C1-C2, unrelated for C1-C3)
  5. Transfer one complaint → verify recipient queue, history, dashboard
  6. Trigger labelled demo overdue rule → verify alert appears
  7. Record an action on the complaint
  8. Dispose a complaint → verify dashboard reflects disposal
  9. Reopen the complaint with reason → verify status history
  10. Verify event history and metric counts
  11. Demonstrate: unauthorized API attempt → 403 Forbidden
  12. Demonstrate: stale update rejection → 409 Conflict

Pass criteria:
  - No case was merged, lost during transfer, or shown as resolved
    merely because a similarity score was high
```
