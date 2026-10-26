# Algorithm — Hybrid Semantic Complaint Matching

> **This is the core intelligence of OneCase.** The Hybrid Semantic Complaint Matching pipeline identifies possible overlapping complaints across AICTE bureaus using a multi-stage AI approach — **never replacing human judgment, only informing it.**

---

## 🗂️ Where It Is Implemented

| Component | File | Purpose |
|-----------|------|---------|
| **Main matching pipeline** | [`backend/app/matching.py`](https://github.com/jitendrachoudhary1401-hue/SIH-Solution/blob/main/backend/app/matching.py) | Text normalization, embedding, top-k retrieval, Cross-Encoder reranking, hybrid scoring, triage, pair persistence |
| **Job queue / worker dispatch** | [`backend/app/jobs.py`](https://github.com/jitendrachoudhary1401-hue/SIH-Solution/blob/main/backend/app/jobs.py) | Leases matching jobs from DB, calls `process()`, handles retries with exponential backoff |
| **Worker process** | [`backend/worker.py`](https://github.com/jitendrachoudhary1401-hue/SIH-Solution/blob/main/backend/worker.py) | Infinite loop: `tick()` → `monitor()` → `scan_pending()` every 2–30 seconds |
| **SLA calculation** | [`backend/app/sla.py`](https://github.com/jitendrachoudhary1401-hue/SIH-Solution/blob/main/backend/app/sla.py) | Timezone-aware deadline arithmetic (elapsed & business-time modes), pause merging |
| **Database models** | [`backend/app/models.py`](https://github.com/jitendrachoudhary1401-hue/SIH-Solution/blob/main/backend/app/models.py) | `Embedding`, `MatchingRun`, `Pair`, `PairScore`, `Job`, `Review` ORM models |
| **Model download** | [`backend/download_models.py`](https://github.com/jitendrachoudhary1401-hue/SIH-Solution/blob/main/backend/download_models.py) | Downloads & pins `all-MiniLM-L6-v2` + `ms-marco-MiniLM-L6-v2` from HuggingFace |
| **API — overlap routes** | [`backend/app/api.py`](https://github.com/jitendrachoudhary1401-hue/SIH-Solution/blob/main/backend/app/api.py) | `GET /api/overlaps`, `POST /api/overlaps/<id>/review` — retrieves pair scores, saves human decisions |
| **UI — Overlap comparison screen** | [`frontend/src/App.tsx`](https://github.com/jitendrachoudhary1401-hue/SIH-Solution/blob/main/frontend/src/App.tsx) | Side-by-side comparison view, shows hybrid scores, triage band, shared terms, explanation |

---

## 1. The Full Pipeline

```
New or revised complaint committed to database
         │
         ▼
  [1] TEXT NORMALIZATION          ← matching.py: normalize()
         │  • Unicode NFKC + casefold
         │  • Strip HTML tags
         │  • Redact emails → [email], phones → [phone]
         │  • Collapse whitespace
         ▼
  [2] INSTITUTION GATE            ← matching.py: process()
         │  • Only verified institutions eligible
         │  • Snapshot all same-institution complaints
         │  • Exclude self; include disposed cases
         ▼
  [3] SENTENCE TRANSFORMER        ← matching.py: LocalModels.encode()
         │  • Model: all-MiniLM-L6-v2 (384-dim)
         │  • Batch size: 16, CPU inference
         │  • L2-normalize each embedding
         │  • Cache in DB: Embedding table
         │  • Detect & flag truncation explicitly
         ▼
  [4] COSINE TOP-K RETRIEVAL      ← matching.py: candidates sort
         │  • cos(A,B) = dot(A_normalized, B_normalized)
         │  • Exact NumPy dot product (no approximate index)
         │  • k = 20 (demo, unvalidated)
         │  • Stable tie-breaking by case ID
         ▼
  [5] CROSS-ENCODER RERANKING     ← matching.py: LocalModels.rerank()
         │  • Model: ms-marco-MiniLM-L6-v2
         │  • Jointly scores BOTH texts together (not independently)
         │  • Raw logit output — NOT a probability
         │  • Detect pair truncation at 512 tokens
         ▼
  [6] HYBRID SCORING              ← matching.py: hybrid()
         │  • H = 0.35·N_sem + 0.55·N_ce + 0.10·category
         │  • N_sem  = (cosine + 1) / 2          [maps -1..1 → 0..1]
         │  • N_ce   = sigmoid(raw logit)         [bounded 0..1]
         │  • category = 1.0 if same category else 0.0
         ▼
  [7] TRIAGE                      ← matching.py: band assignment
         │  • H ≥ 0.72  → "high"      → priority human review
         │  • H ≥ 0.45  → "uncertain" → review with uncertainty shown
         │  • H < 0.45  → "low"       → retained as machine evidence
         ▼
  [8] PERSIST & NOTIFY            ← matching.py: DB write + notify()
         │  • Save MatchingRun, Pair, PairScore with full evidence JSON
         │  • Verify captured revisions still match before commit
         │  • Notify authorized reviewers for high/uncertain pairs
         ▼
  [9] HUMAN REVIEW                ← api.py + frontend
         │  • Reviewer sees both complaints side-by-side
         │  • Sees: cosine, CE signal, signals dict, hybrid H, band
         │  • Choices: "related" | "unrelated" | keep "pending"
         │  • Requires: mandatory reason, server permission check
         │  • Result: immutable Review record — cases NEVER merged
```

---

## 2. Normalization Function

**File:** `backend/app/matching.py` — `normalize(text)`

```python
def normalize(text):
    text = html.unescape(re.sub(r"<[^>]*>", " ", text))       # Strip HTML
    text = unicodedata.normalize("NFKC", text).casefold()      # NFKC + lowercase
    text = re.sub(r"[\w.+-]+@[\w.-]+\.[a-z]{2,}", " [email] ", text)   # Redact email
    text = re.sub(r"(?<!\d)(?:\+91[ -]?)?[6-9]\d{9}(?!\d)", " [phone] ", text)  # Redact phone
    return re.sub(r"\s+", " ", text).strip()
```

**Why:** Removes markup, normalizes Unicode variants, reduces personal data in derived matching text, ensures consistent tokenization across complaints.

---

## 3. Hybrid Score Formula

**File:** `backend/app/matching.py` — `hybrid(cosine, logit, category_agrees, weights)`

```python
def hybrid(cosine, logit, category_agrees, weights=None):
    weights = weights or {"semantic": .35, "reranker": .55, "category": .10}
    signals = {
        "semantic":  max(0., min(1., (float(cosine) + 1) / 2)),       # cosine → [0,1]
        "reranker":  1 / (1 + math.exp(-max(-80., min(80., float(logit))))),  # sigmoid
        "category":  float(category_agrees)                            # 0 or 1
    }
    return sum(weights[k] * signals[k] for k in weights), signals
```

| Signal | Weight | Transform | Meaning |
|--------|--------|-----------|---------|
| `semantic` | 35% | (cosine+1)/2 | Sentence Transformer embedding similarity |
| `reranker` | 55% | sigmoid(logit) | Cross-Encoder joint pair relevance |
| `category` | 10% | 0/1 boolean | Structured evidence: same complaint category |

> ⚠️ **These weights are demo values — unvalidated on real AICTE data.** The spec requires selection on labelled validation data.

---

## 4. Triage Thresholds

```
H ≥ 0.72  →  🔴 HIGH       → Priority review queue, reviewer notified
H ≥ 0.45  →  🟡 UNCERTAIN  → Review with uncertainty indicator shown
H < 0.45  →  ⚪ LOW        → Machine evidence retained; no auto-rejection
```

Thresholds are configured in `LocalModels.bundle`:

```python
"low_threshold":  0.45,
"high_threshold": 0.72,
```

> ⚠️ Demo thresholds — must be calibrated on held-out labelled data before production use.

---

## 5. Model Loading — `LocalModels` Class

**File:** `backend/app/matching.py` — `LocalModels`

```python
class LocalModels:
    def __init__(self, root):
        self.encoder = SentenceTransformer(
            str(root / "embedding"),
            device="cpu",
            local_files_only=True,
            trust_remote_code=False     # Security: no remote code execution
        )
        self.reranker = CrossEncoder(
            str(root / "reranker"),
            device="cpu",
            local_files_only=True,
            trust_remote_code=False,
            max_length=512,
            activation_fn=torch.nn.Identity()   # Raw logits, not auto-sigmoid
        )
```

**Key security constraints:**
- `local_files_only=True` — inference never makes network calls
- `trust_remote_code=False` — no untrusted model code executes
- Models must be pre-downloaded via `download_models.py`

---

## 6. Model Download

**File:** `backend/download_models.py`

```python
for kind, repo in [
    ("embedding", "sentence-transformers/all-MiniLM-L6-v2"),
    ("reranker",  "cross-encoder/ms-marco-MiniLM-L6-v2")
]:
    revision = HfApi().model_info(repo).sha          # Pin exact commit SHA
    snapshot_download(repo, revision=revision, ...)
    manifest[kind] = {"model": repo, "revision": revision}
```

Run once before starting the worker:

```powershell
.venv\Scripts\python.exe backend/download_models.py
```

Models are saved to `.runtime/models/` with a `manifest.json` tracking exact revisions.

---

## 7. Embedding Caching

**File:** `backend/app/matching.py` — inside `process()`

Embeddings are **stored in the database** (`Embedding` table) and **reused** if the complaint revision + model revision match:

```python
stored = db.session.scalar(
    select(Embedding).where(
        Embedding.complaint_id == c.id,
        Embedding.revision == c.content_revision,
        Embedding.model == model_key
    )
)
if stored:
    vectors[c.id] = np.array(stored.vector)
else:
    vec = models.encode([texts[c.id]])[0]
    # ... validate, L2-normalize, save to DB
```

**Stored fields:** `complaint_id`, `revision`, `model` (revision SHA), `digest` (SHA-256 of normalized text), `vector` (list of floats), `truncated` (bool).

---

## 8. Stale-Revision Guard

A critical concurrency safety check before committing results:

```python
# Model inference can take time — recheck ALL captured revisions before committing
db.session.expire_all()
for cid, version in revisions.items():
    fresh = db.session.scalar(
        select(Complaint).where(Complaint.id == cid).with_for_update()
    )
    if fresh.content_revision != version:
        db.session.rollback()
        return "superseded"   # Discard stale results; new job will be queued
```

This ensures results are never committed for complaints that changed during long inference.

---

## 9. Job Queue and Retry Logic

**File:** `backend/app/jobs.py` — `tick()`

```
Job states: queued → running → completed / failed / superseded

Retry policy:
  - Max 3 attempts
  - Exponential backoff: 30 × 2^attempts seconds
  - Lease timeout: 15 minutes (allows worker crash recovery)
  - SKIP LOCKED: supports multiple PostgreSQL workers safely
```

Worker loop (`backend/worker.py`):
```python
while True:
    processed = tick()     # Process one matching job
    monitor()              # SLA alerts + bottleneck checks
    scan_pending()         # Quarantine scan for attachments
    time.sleep(2 if processed else 30)
```

---

## 10. Evidence Stored Per Pair

Every scored pair saves a rich JSON evidence blob:

```json
{
  "cosine": 0.847,
  "reranker_raw": 3.21,
  "signals": {
    "semantic": 0.924,
    "reranker": 0.961,
    "category": 1.0
  },
  "hybrid": 0.941,
  "retrieval_rank": 1,
  "reranked_rank": 1,
  "bundle": { "embedding": {...}, "reranker": {...}, "weights": {...} },
  "revisions": { "42": 3, "57": 1 },
  "truncated": false,
  "category_agreement": true,
  "shared_terms": ["refund", "fees", "admission", "2026"],
  "explanation": "Same verified institution. Category agreement is structured evidence; shared terms are lexical evidence, not neural attribution..."
}
```

---

## 11. SLA Calculation

**File:** `backend/app/sla.py` — `calculate(origin, minutes, mode, calendar, pauses)`

Two modes:
1. **`elapsed`** — wall-clock time minus authorized pause intervals
2. **`business`** — walks working-day intervals (Mon–Fri, 9am–5pm IST by default), skipping holidays and authorized pauses

```python
@dataclass(frozen=True)
class Calendar:
    version: str = "illustrative-business-v1"
    timezone: str = "Asia/Kolkata"
    weekdays: tuple = (0, 1, 2, 3, 4)    # Mon–Fri
    intervals: tuple = ((9, 17),)          # 9am–5pm local
    holidays: frozenset[date] = field(default_factory=frozenset)
```

**Important:** No status label (e.g. `awaiting_information`) automatically pauses the clock. Pauses require an explicit permitted recorded event.

---

## 12. Bottleneck Detection

**File:** `backend/app/jobs.py` — `monitor()`

Three rules checked on every worker cycle:

| Rule | Threshold | Notification |
|------|-----------|-------------|
| Repeated transfers | ≥ 3 transfers in 30 days | Bottleneck alert to current owner |
| Transfer acknowledgement wait | > 48 hours unacknowledged | Bottleneck alert to current owner |
| Bureau overdue backlog | ≥ 50% overdue with min 5 active cases | Bureau lead notified |

All alerts are **deduplicated** by unique keys — same rule+entity+window never generates duplicate notifications.

---

## 13. What the Algorithm Does NOT Do

> These are hard constraints, not implementation choices.

- ❌ **Never merges complaints** — even high-scoring pairs remain separate
- ❌ **Never changes ownership** based on similarity
- ❌ **Never disposes a complaint** automatically
- ❌ **Never calls external APIs** for inference (fully local)
- ❌ **Never falls back silently** to TF-IDF if the model fails (explicit `failed` state)
- ❌ **Never treats scores as probabilities** of duplication or guilt

---

## 14. Comparison Baselines (Evaluation Only)

The spec requires evaluation of all four methods on the same labelled corpus:

| Method | Purpose |
|--------|---------|
| Exact rules | Research baseline |
| TF-IDF / cosine | Research baseline (`scikit-learn`) |
| Sentence Transformer cosine | Ablation (no reranker) |
| **Hybrid + Cross-Encoder** | **Required target solution** |

TF-IDF is only a comparison baseline — it must **never** be labelled as the completed target algorithm.

---

## 15. Evaluation Metrics

| Metric | Definition |
|--------|------------|
| Precision | TP / (TP + FP) |
| Recall | TP / (TP + FN), including candidate/gate misses |
| F1 | Harmonic mean of precision and recall |
| False-positive rate | FP / (FP + TN) on explicitly defined pair universe |
| Recall@k | True related candidates in top-k / all known related candidates |
| Gate coverage | Known related pairs surviving candidate gates / all known related pairs |
| Latency | p50/p95 for: embedding · retrieval · reranking · total |

---

## 16. Models Used

| Role | Model | Dimensions | Notes |
|------|-------|-----------|-------|
| Sentence Transformer | `sentence-transformers/all-MiniLM-L6-v2` | 384-dim | Starting candidate; validate language coverage on complaint data |
| Cross-Encoder | `cross-encoder/ms-marco-MiniLM-L6-v2` | N/A (logit) | Starting candidate; not AICTE-trained; subject to evaluation |

Both are **pinned by exact commit SHA** in `manifest.json` to ensure reproducibility.
