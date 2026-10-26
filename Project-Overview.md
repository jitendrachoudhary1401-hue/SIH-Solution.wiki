# Project Overview

**OneCase** is an officer-facing platform for monitoring institution-related complaint cases across AICTE bureaus and cells, including the **Regulation Bureau (RB)** and **Public Grievance Redressal Cell (PGRC)**. It connects institution identity, complaint ownership, possible overlaps, deadlines, actions, and reports in one authorized workspace.

> **Problem Statement:** SIH26264 | **Version:** 1.1 | **Date:** 26 October 2026

---

## 1. Product Purpose

The core problem OneCase solves is **coordination**: officials need to know:

- Whether another bureau is working on a related issue
- Who currently owns each complaint
- What has happened (full audit trail)
- What requires action next (upcoming deadlines, pending reviews)

---

## 2. Goals and Success Criteria

| Goal | Acceptance Evidence |
|------|---------------------|
| Consolidate institution history | A verified institution lookup returns all complaints the officer is permitted to see, across participating bureaus |
| Make ownership unambiguous | Every active case has one current bureau and one accountable officer; transfer tests preserve this invariant |
| Surface possible overlap | Labelled related pairs are evaluated; suggestions include scores and reasons for human review |
| Preserve accountability | Successful case mutations and action events commit atomically and survive restart |
| Expose delays | Configured approaching/overdue cases produce persistent, deduplicated alerts |
| Produce trustworthy analytics | Dashboard counts and report exports reconcile with scoped complaint queries |
| Protect access | Negative API tests block unauthorized cases, documents, counts, and audit fields |

---

## 3. Complaint Statuses

| Status | Meaning |
|--------|---------|
| `received` | Complaint registered, not yet under examination |
| `under_review` | Officer is actively examining the complaint |
| `awaiting_information` | Waiting for more information from the complainant |
| `disposed` | Case closed with recorded reason |

**Active** means any status except `disposed`. Reopening is a recorded transition from `disposed` → `under_review`.

### Allowed Transitions

| From | To | Condition |
|------|----|-----------|
| `received` | `under_review` | Authorized officer starts examination |
| `received` | `disposed` | Authorized disposal with recorded reason |
| `under_review` | `awaiting_information` | Information requested; next action recorded |
| `awaiting_information` | `under_review` | Information received or reason to resume recorded |
| `under_review` | `disposed` | Authorized disposal with reason and supporting action |
| `awaiting_information` | `disposed` | Authorized reasoned disposal — no silent timeout closure |
| `disposed` | `under_review` | Authorized reopening with mandatory reason |

---

## 4. Key Business Rules

- **Institution ≠ Complaint.** A shared institution does not prove two complaints are related.
- **Transfer ≠ Status change.** A transfer changes ownership; it does not alter complaint status.
- **Overdue ≠ Status.** Overdue is a computed deadline condition, not a complaint status.
- **Overlap suggestion ≠ Finding.** Machine-generated matching suggestions never merge, dispose, or change the owner of a complaint.
- **Every complaint has one owner.** Registration must select a valid current bureau + officer; no case may be left unowned.
- **Audit history is append-only.** Corrections to historical actions are new events referencing the original; ordinary users cannot edit/delete action history.
- **SLA pauses require a permitted recorded event.** Awaiting-information status alone does not pause a deadline unless an explicit versioned policy provides that behavior.
- **Hybrid scores ≠ Probabilities.** Scores combine normalized semantic, reranker, and structured signals — they are not probabilities of duplication.

---

## 5. Principal User Stories

1. An officer registers a complaint against a selected institution and sees a permanent case reference and owner.
2. A reviewer compares two differently worded complaints from RB and PGRC, reads the matching evidence, and records a reasoned decision.
3. A lead transfers a case and confirms that the recipient queue, action history, and dashboard reflect the saved owner.
4. An officer receives an approaching-deadline alert and records the next action.
5. An executive filters the dashboard by bureau and date and drills into a permitted case list.
6. An auditor follows the action sequence and exports only the approved scope.

---

## 6. Reporting Definitions

| Metric | Definition |
|--------|------------|
| Total complaints | Distinct complaint IDs in authorized scope, filtered by receipt date when a period is selected |
| Active complaints | Same cohort whose current status is not `disposed` |
| Overdue complaints | Active cohort members with a due timestamp earlier than the report `asOf` |
| Awaiting overlap review | Distinct pending candidate pairs with both cases authorized (counted as pairs) |
| Confirmed overlaps | Distinct human-confirmed related pairs — machine high-relevance pairs never count |
| Received series | Distinct complaints received in each weekly bucket |
| Disposal series | Disposal events in each bucket; a reopened+disposed complaint produces another event |
| Ageing | Active cases grouped by elapsed time since receipt at `asOf` |
| Resolution duration | Time between start and disposal of a defined lifecycle episode |
| SLA compliance | Eligible disposed episodes completed within the applicable deadline / disposed episodes with known deadlines |

---

## 7. Nonfunctional Requirements

- **Timezone:** UTC persistence; default presentation in **Asia/Kolkata**.
- **Accessibility:** Target WCAG 2.2 AA — keyboard access, labeled controls, visible focus, reduced motion.
- **Security:** Argon2id password hashing, HttpOnly cookies, session revocation, CSRF controls, rate limits.
- **Integrity:** Row/field authorization before aggregation, pagination, facets, and export.
- **Reliability:** Transactional writes, optimistic concurrency checks, durable job retries, tested backup/restore.
- **Performance target (demo):** p95 filtered reads < 1 second, match completion < 10 seconds on a 10,000-complaint synthetic dataset.

---

## 8. Delivery Stages

| Stage | Focus |
|-------|-------|
| 1. Foundation | Schema, migrations, seeded synthetic institutions, officer access, permission tests |
| 2. Case lifecycle | Registration, detail, assignments, actions, documents, transfers |
| 3. Coordination | Exact/TF-IDF baselines, semantic top-k retrieval, Cross-Encoder reranking, hybrid triage, review queue |
| 4. Monitoring | SLA/calendar calculations, escalation jobs, priority queues, bottleneck flags, dashboard |
| 5. Verification | End-to-end demo, matching evaluation, accessibility checks, backup/restore exercise |

### Release Gate

Create a PGRC complaint → create a differently worded RB complaint → review the suggestion → transfer one case → trigger an illustrative deadline alert → dispose and reopen a case → demonstrate consistent history and counts → demonstrate a **denied direct API request**.

---

## 9. Related Specification Documents

| File | Description |
|------|-------------|
| `01_PRD.md` | This Product Requirements Document |
| `02_Tech_Stack.md` | Technology decisions and configuration |
| `03_Architecture.md` | System architecture and data model |
| `04_Workflow.md` | User workflows |
| `05_Algorithm.md` | Hybrid semantic matching specification |
| `06_UI_UX_Design.md` | UI/UX screen design |
| `08_Users_and_Detailed_Roles.md` | Roles and permission model |
| `09_Security.md` | Security requirements |
