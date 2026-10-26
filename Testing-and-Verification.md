# Testing and Verification

> CI runs these checks with a disposable local database and synthetic data. No real credentials or complaint data are used in tests.

---

## 1. Test Suite Overview

| Layer | Tool | Location | Coverage |
|-------|------|----------|---------|
| Backend unit + integration | **pytest** | `backend/tests/` | Workflow, permissions, transactions, algorithm |
| Frontend unit | **Vitest + RTL** | `frontend/tests/` | UI components and state logic |
| End-to-end | **Playwright** | `frontend/tests/` | Officer journeys, accessibility |
| Algorithm evaluation | **pytest + evaluate.py** | `backend/evaluate.py` | Matching pipeline comparison |

---

## 2. Running Tests

### Backend Tests

```powershell
# Install test dependencies
.venv\Scripts\python.exe -m pip install -r backend\requirements-test.txt

# Run all backend tests
.venv\Scripts\python.exe -m pytest backend\tests -q

# Run with verbose output
.venv\Scripts\python.exe -m pytest backend\tests -v

# Run a specific test file
.venv\Scripts\python.exe -m pytest backend\tests\test_matching.py -v
```

### Frontend E2E Tests (Playwright)

```powershell
Set-Location frontend
$env:PLAYWRIGHT_BROWSERS_PATH = Join-Path (Resolve-Path '..').Path '.runtime\playwright'
npx playwright install chromium
npm run test:e2e
```

### Full Verification Run

```powershell
# Build
npm run build

# Backend tests
.venv\Scripts\python.exe -m pytest backend\tests -q

# Frontend E2E
Set-Location frontend
npm run test:e2e
```

---

## 3. Backend Test Coverage

### Permission Tests

These verify **deny by default** — the most critical test category:

| Test | Expected |
|------|---------|
| Unauthenticated request to any endpoint | `401 Unauthorized` |
| Officer accessing another bureau's case (no grant) | `403 Forbidden` |
| Reviewer accessing pair without access to both cases | `403 Forbidden` |
| Executive trying to drill into restricted case via counts | `403 Forbidden` |
| Auditor modifying case outcome | `403 Forbidden` |
| Admin reading complaint content (no default access) | `403 Forbidden` |
| Worker setting human overlap decision | `403 Forbidden` |
| Respondent verifying its own compliance | `403 Forbidden` |

### Workflow Tests

| Test | Verified |
|------|---------|
| Complaint registration creates reference, assignment, action_event, job | ✓ |
| Repeated registration with same idempotency key returns original | ✓ |
| Invalid status transition returns 422 | ✓ |
| Transfer changes owner atomically | ✓ |
| Transfer with stale version returns 409 | ✓ |
| Concurrent competing transfer (optimistic concurrency) | ✓ |
| Disposal stops deadline alerts | ✓ |
| Reopening from disposed requires reason | ✓ |

### Transaction Tests

| Test | Verified |
|------|---------|
| Registration rollback on validation failure (no partial complaint) | ✓ |
| Transfer rollback on recipient validation failure | ✓ |
| Action event committed atomically with case update | ✓ |
| Notification deduplication (same dedup_key) | ✓ |
| Job deduplication (same dedup_key) | ✓ |

### Algorithm Tests (backend/tests/)

| Test | Verified |
|------|---------|
| `normalize()` removes HTML, casefolds, redacts email/phone | ✓ |
| `hybrid()` weights sum to 1.0 | ✓ |
| `hybrid()` raises ValueError on invalid weights | ✓ |
| Cosine similarity computed correctly | ✓ |
| Triage band assignment (high/uncertain/low) | ✓ |
| Stale revision guard (superseded job returns "superseded") | ✓ |
| Model load failure surfaces correct error state | ✓ |
| Matching failure does not roll back the saved complaint | ✓ |
| Pair uniqueness constraint (case_a < case_b) | ✓ |
| Human review decision preserved after rescore | ✓ |

---

## 4. SLA Calculation Tests

Tests for `backend/app/sla.py`:

| Test | Verified |
|------|---------|
| Elapsed-time deadline crosses pause correctly | ✓ |
| Business-time deadline skips weekends | ✓ |
| Business-time deadline skips holidays | ✓ |
| Overlapping pauses merged correctly | ✓ |
| DST boundary behavior (fold=0) | ✓ |
| `end <= start` pause rejected | ✓ |
| Non-timezone-aware origin rejected | ✓ |

---

## 5. End-to-End Acceptance Scenario (Playwright)

Full officer journey tested in CI:

```
1. Navigate to login screen → verify Three.js background renders (or static fallback)
2. Login with synthetic officer credentials
3. Dashboard loads → KPI cards show counts
4. Institution search → select institution → view complaint history
5. Register complaint:
     - Fill all required fields
     - Submit → verify permanent reference appears
     - Matching state shows "queued" or "processing"
6. View complaint detail → add an action/remark
7. Transfer complaint to another bureau:
     - Select recipient
     - Confirm → verify new owner shown
     - Verify transfer event in history
8. Login as reviewer → navigate to overlap queue
9. Open pair comparison → verify both complaints shown
10. Record "related" decision with reason
11. Verify decision persists after page reload
12. Trigger demo deadline → verify overdue alert appears in notifications
13. Dispose complaint with reason → verify status shows "disposed"
14. Reopen complaint with reason → verify status returns to "under_review"
15. Verify action history shows all events in order
16. Dashboard KPI counts updated to reflect disposal and reopening
17. Logout → verify session revoked (subsequent request returns 401)
```

### Negative Tests (Playwright)

```
1. Attempt direct API call to another bureau's case → 403
2. Submit stale version update → 409 with conflict message
3. Submit form without required fields → validation errors, no submission
4. Attempt login with wrong password → generic error (no account leak)
5. Sign in without WebGL → static dot pattern shown (no JavaScript error)
```

### Responsive Layout Tests

```
1. 360px mobile width — no horizontal overflow; login form scrollable
2. 768px tablet — sidebar collapsible
3. 1440px desktop — full sidebar + charts layout
4. Browser zoom to 200% — layout preserved
```

### Accessibility Tests

```
1. Keyboard-only navigation through login form
2. Keyboard-only transfer interaction (dialog opens, focus trapped, closes)
3. Keyboard-only overlap review (mark related with keyboard only)
4. Screen reader: dashboard KPIs announced correctly
5. Reduced motion: action log animations disabled
6. Color blindness: status indicators have non-color labels
7. Chart has accessible summary table alternative
```

---

## 6. Algorithm Evaluation (`backend/evaluate.py`)

Compares four methods on the same held-out labelled corpus:

| Method | Description |
|--------|-------------|
| Exact rules | Rule-based exact matching |
| TF-IDF / cosine | scikit-learn baseline (fitted on training split only) |
| Sentence Transformer cosine | Embedding similarity only (ablation — no reranker) |
| **Hybrid + Cross-Encoder** | **Required target pipeline** |

### Evaluation Metrics Reported

| Metric | Formula |
|--------|---------|
| Precision | TP / (TP + FP) |
| Recall | TP / (TP + FN) including candidate/gate misses |
| F1 | Harmonic mean of precision and recall |
| False-positive rate | FP / (FP + TN) on defined pair universe |
| Recall@k | True related candidates in top-k / all known related candidates |
| Gate coverage | Known related pairs surviving candidate gates / all known related pairs |
| Latency (p50/p95) | Embedding · retrieval · reranking · total |

### Test Dataset Requirements

- Institution-stratified split (train/validation/held-out test)
- Tuning of weights, k, transforms, and thresholds on validation only
- Freeze all parameters before held-out testing
- Must include:
  - Paraphrased complaint pairs (related)
  - Same-institution, different-issue pairs (unrelated)
  - Similar institution name, different institution (unrelated)
  - Negation cases
  - Long text (truncation behaviour)
  - Missing fields (incident dates, references)

### Running the Evaluation

```powershell
.venv\Scripts\python.exe backend\evaluate.py --help
```

> ⚠️ **Do not invent accuracy results.** Report sample sizes, class balance, confusion counts, dataset splits, and model/configuration versions. Mark metrics as undefined when denominators are zero.

---

## 7. Neon Integration Tests

Opt-in real Neon service checks (isolated branch, private environment file):

```powershell
# Requires NEON_TEST_DATABASE_URL and NEON_TEST_STORAGE_* set
.venv\Scripts\python.exe -m pytest backend\tests -m neon -v
```

Verified on an isolated synthetic branch:
- Actual Postgres persistence (complaint survives restart)
- Authentication round-trip
- Private object upload + authorized download
- Quarantine denial (scan_state != clean)
- Cross-bureau access denial

---

## 8. Release Gate Checklist

Before declaring the release complete, all of these must pass:

- [ ] `npm run build` succeeds (no TypeScript errors)
- [ ] `pytest backend/tests -q` — all tests pass
- [ ] `npm run test:e2e` — all Playwright tests pass
- [ ] End-to-end acceptance scenario completed successfully
- [ ] Matching evaluation run with actual reported metrics (not invented)
- [ ] Hybrid + Cross-Encoder pipeline demonstrated on two paraphrased RB/PGRC complaints
- [ ] Unrelated same-institution complaint correctly scored low
- [ ] Denied direct API request demonstrated (403)
- [ ] Stale update rejection demonstrated (409)
- [ ] Backup + restoration exercise verified with a synthetic case
- [ ] Accessibility checks verified (WCAG 2.2 AA target)
- [ ] TF-IDF run NOT labeled as the completed target algorithm anywhere in the UI
