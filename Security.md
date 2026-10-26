# Security

> **Version:** 1.0 | **Date:** 26 October 2026 | Status: Proposed implementation requirements. No penetration test or vulnerability scan has been performed.

---

## 1. Scope

Protect: complaint confidentiality · officer identity · evidence integrity · accountable ownership · service availability

Stack in scope: React/TypeScript frontend · Flask API · PostgreSQL · Neon Object Storage · local semantic-matching worker.

---

## 2. Threat Model

### Assets

- Complaint descriptions and personal information
- Salary/service records, certificates, and other supporting evidence
- Officer credentials, session cookies, database credentials, deployment secrets
- Institution identity, current ownership, deadline policies, committee/proceeding records
- Model artifacts, embeddings, scoring configurations, review labels, evaluation datasets
- Action history, audit evidence, backups, and generated case packets

### Main Threats

| Threat | Example | Required Defense |
|--------|---------|-----------------|
| Cross-bureau disclosure | Changing a case ID retrieves another bureau's salary evidence | Object/field authorization on every backend operation |
| Account takeover | Phished officer session used to download documents | Strong authentication, revocation, step-up checks, anomaly alerts |
| Insider misuse | Respondent or conflicted officer verifies its own compliance | Explicit role separation and case-specific conflict checks |
| Malicious attachment | Evidence file attacks a parser or viewer | Quarantine, validation, isolation, resource limits |
| Supply-chain compromise | Dependency install steals database/CI secrets | Locked trusted artifacts, isolated builds, restricted secrets |
| Unsafe model loading | Downloaded serialized weights execute code | Reviewed pinned models, safer formats, `trust_remote_code=False` |
| Workflow tampering | Concurrent requests change owner or close a case improperly | Version checks, transactional events, idempotency, authorized transitions |
| Resource exhaustion | Large descriptions or repeated reranking requests overload workers | Size/rate/queue limits and bounded inference |
| Ransomware/data destruction | Case data or backups encrypted/deleted | Separate backup privileges and verified restoration |

---

## 3. Implementation Priorities

| Priority | Controls |
|----------|---------|
| **P0 — before any shared demo** | Synthetic-only data · provisioned accounts · backend authorization · secure secret handling · private evidence · input limits · transactional history · clean dependency/model artifacts |
| **P0 — before real-data/internet deployment** | HTTPS · hardened production config · privileged-user MFA · session revocation · verified attachment quarantine/scanning · sensitive-data protection · monitoring · tested backups · incident ownership |
| **P1 — operational hardening** | Centralized alerting · periodic grant review · automated dependency/model inventory checks · case-specific exposure review · incident exercises |

---

## 4. Authentication

### SEC-01 — Officer Accounts
- Provision accounts through an authorized process only
- No public form or client-supplied role may grant officer, reviewer, or administrator privilege
- Disable inactive/compromised accounts and revoke sessions promptly

### SEC-02 — Passwords
- **Argon2id** through `argon2-cffi` with per-password salts
- Permit long passphrases and password managers
- Reject known-compromised passwords (without disclosing plaintext)
- Implementation: `backend/app/api.py` — `PasswordHasher()` + `DUMMY_HASH` for constant-time

### SEC-03 — Authentication Abuse
- Generic failure responses (never reveals whether account exists)
- Layered account/IP throttling with bounded backoff
- Avoid permanent lockout (denial-of-service to legitimate officers)
- Restricted administrative account recovery with audit trail

### SEC-04 — MFA and Sensitive Actions
- **TOTP** (PyOTP) with encrypted secrets (Fernet)
- Require MFA for production privileged access
- Prefer phishing-resistant WebAuthn/passkeys where supported
- Require recent authentication for: role changes · bulk sensitive downloads · credential changes
- Must have a tested recovery process — not just a decorative MFA screen

### SEC-05 — Sessions
- Opaque server-side sessions stored in PostgreSQL (`session` table)
- Token **digest** stored in DB (not the raw token)
- `HttpOnly` cookie; `Secure` in HTTPS; appropriate `SameSite`; CSRF validation
- Idle + absolute expiry; rotation on auth/privilege changes
- Revocation on logout/account compromise
- **Never** store session tokens in URLs or `localStorage`

---

## 5. Authorization

### SEC-06 — Deny by Default
- Apply effective permission + bureau/region/institution/case scope + appointment validity + field permissions + conflict constraints on the **server**
- Check on: case reads · mutation endpoints · pair retrieval · downloads · search facets · counts · notifications · reports · case packets · background job result delivery
- **Random identifier is not access control. UI hiding is not enforcement.**

### SEC-07 — Pair Confidentiality
- Reviewer must be permitted to see **both** complaints before receiving comparison, score explanation, or candidate count
- Do not leak an inaccessible complaint through a title, category, snippet, notification, or total

### SEC-08 — Field Minimization
- Sensitive complaint fields excluded from responses unless permission includes them
- Audit fields (raw changes, restricted evidence) require separate permissions
- Analytics and exports apply row/field authorization before aggregation

### SEC-09 — Idempotency and Versioning
- Request idempotency keys scoped by actor/operation
- Same key + same digest replays original result; changed payload conflicts
- Complaint `version` column for optimistic concurrency — stale writes return `409 Conflict`

---

## 6. Evidence Handling

### SEC-10 — Upload Validation
- Server validates: media type (not just file extension) · file size (`MAX_UPLOAD_BYTES`) · filename sanitization
- Attachments quarantined in `pending` scan state before download is permitted

### SEC-11 — Quarantine and Scanning
- All uploaded files enter `scan_state = "pending"`
- Scanner (`backend/app/documents.py` — `scan_pending()`) runs on every worker cycle
- Files with `scan_state = "quarantined"` → download denied with clear error
- Only `scan_state = "clean"` files are delivered after authorization recheck

### SEC-12 — Private Storage
- Attachments stored in private Neon Object Storage bucket (`assets`)
- Not accessible via public URL
- Every download rechecks both case authorization AND document authorization
- Storage key never leaked in API responses; delivery uses a signed/proxied path

---

## 7. Model Security

### SEC-13 — Safe Model Loading
- `local_files_only=True` — inference never makes network calls
- `trust_remote_code=False` — no untrusted model code executes
- Only `.json`, `.txt`, `.safetensors`, `.model`, `.vocab` patterns downloaded
- Models pinned by exact HuggingFace commit SHA in `manifest.json`
- No serialized Python objects (pickle/joblib) for model weights

### SEC-14 — Inference Scope
- Complaint text stays within the OneCase system boundary
- No complaint text sent to external AI APIs
- Matching evidence JSON stored in PostgreSQL (encrypted at rest by Neon)

---

## 8. Input Security

### SEC-15 — Input Validation
- All API inputs validated with **Pydantic v2** (server-side, not just client)
- `extra="forbid"` on all input models — no unexpected fields accepted
- String fields have explicit `min_length` and `max_length`
- SQL injection prevented by SQLAlchemy parameterized queries
- XSS prevented by React's default escaping + CSP headers

### SEC-16 — Rate Limiting
- Flask-Limiter on all sensitive endpoints (login, registration, sensitive actions)
- Local in-memory limits for single-instance; **shared Redis required in production** for multi-worker
- Bounded exponential backoff — no permanent lockout

---

## 9. Cookie and CSRF Security

- `HttpOnly` — JavaScript cannot access session cookie
- `Secure` — cookie only sent over HTTPS in production (`COOKIE_SECURE=true`)
- `SameSite` — configured to prevent cross-site request forgery
- **CSRF token** — validated on all state-changing requests
- Cookie `Scope` — host-only where practical

---

## 10. Secrets Management

| Secret | Location | Notes |
|--------|---------|-------|
| `SECRET_KEY` | Render env var | Never in code or `.env.example` |
| `MFA_ENCRYPTION_KEY` | Render env var | Valid Fernet key |
| `DATABASE_URL` | Render env var | Never in `VITE_*` variables |
| `NEON_STORAGE_*` | Render env var | Never in frontend |
| `BACKEND_URL` | Vercel env var (server-side proxy) | Never in `VITE_*` |

**`.env.example` contains names and safe placeholders only — no real values.**

---

## 11. Supply-Chain Security

### Recent Advisories (checked 26 October 2026)

| Date | Finding | OneCase Action |
|------|---------|---------------|
| 21 Oct 2026 | Node.js security releases (DNS/TLS, CVE-2026-111497 Brotli) | Use a supported patched Node.js release; rebuild artifacts |
| 23 Oct 2026 | CERT-In: LiteLLM 1.107.0 compromise (not in OneCase stack) | Audit direct/transitive packages before declaring unaffected |
| 28 Jul 2026 | GitHub: npm/Actions supply-chain attack patterns | Review exact package identities; restrict build privileges; prevent untrusted code from accessing deployment secrets |

### Mitigations
- Lock dependency files (`requirements-lock.txt`, `package-lock.json`) committed to VCS
- Exact model revisions pinned in `manifest.json`
- CI builds in isolated environments with restricted secrets
- No untrusted packages installed during inference

---

## 12. Logging and Monitoring

### What to Log
- Actor + action + outcome for every state-changing request
- Failed/denied attempts (separate from successful domain changes)
- Worker job outcomes, latency, retry counts
- Session creation/revocation events

### What NOT to Log
- Credentials or session tokens
- Unrestricted complaint descriptions or sensitive evidence
- Personal information beyond what is needed for audit

**Reference:** [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

### Monitoring Targets
- API availability + response time
- Failed matching jobs + worker lag
- Failed deadline scans
- Attachment quarantine backlog

---

## 13. Backup and Recovery

- Database backups include: PostgreSQL data + attachment metadata
- Object storage backups include: actual attachment bytes
- Restoration must be **verified** using a synthetic case with its history and attachment
- Backup storage access requires separate privileges (not the same as application credentials)
- Tested restoration procedure documented before real-data deployment

---

## 14. Security Acceptance Tests

```
1.  Change a case ID in the URL → must get 403, never see other bureau's data
2.  Change an attachment ID → must get 403 if not authorized for that case
3.  Reviewer cannot see pair details unless both cases are permitted
4.  Committee participant loses access after appointment expiry/recusal
5.  Respondent cannot verify its own compliance item or close the case
6.  Administrator can disable an account without reading complaint documents
7.  Executive cannot infer restricted details through counts or facets
8.  Worker events are machine events — cannot be labeled as human decisions
9.  External referral does not change internal owner until a valid transfer commits
10. Session is revoked on logout → subsequent requests return 401
11. Expired session on case form → redirect, no silent discard of form
12. Stale version update → 409 Conflict, not silent overwrite
13. Upload of malicious file → quarantine → download denied
14. Login rate limiting activates after repeated failures
```
