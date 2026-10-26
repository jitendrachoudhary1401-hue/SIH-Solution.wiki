# UI/UX Design

> **Version:** 1.1 | **Date:** 26 October 2026 | Design goal: Help an authorized officer answer five questions quickly — Which institution? Who owns this? What happened? Is another bureau handling something related? What must happen next?

---

## 1. Information Architecture

| Screen | Route | Primary Task |
|--------|-------|-------------|
| Officer sign-in | `/officer/login` | Authenticate a provisioned officer |
| Dashboard | `/dashboard` | Identify workload, overdue cases, and pending overlap review |
| Complaint list | `/complaints` | Search/filter cases |
| Complaint detail | `/complaints/:id` | Inspect issue, owner, next action, evidence, and history |
| Institution directory | `/institutions` | Find the canonical institution |
| Institution detail | `/institutions/:id` | View permitted cross-bureau complaint history |
| Overlap queue | `/overlaps` | Review possible relationships |
| Overlap comparison | `/overlaps/:id` | Compare two cases and record a decision |
| Alerts | `/alerts` | Act on assignment, deadline, and review notifications |
| Action logs | `/audit-logs` | Inspect authorized event history |

Transfer is a **case-detail action** (dialog/sheet), not a separate page.

---

## 2. Visual System

| Design Principle | Implementation |
|-----------------|---------------|
| Spacing | 8px rhythm; 4px adjustments where needed |
| Borders | Restrained cards, thin borders, consistent rounding |
| Colors | Tailwind + shadcn semantic tokens (background, foreground, card, border, muted, primary, warning, destructive) |
| Themes | Light and dark mode on dashboard/history; dark treatment on auth screen |
| Typography | Project font or locally available sans-serif; tabular numerals for counts/timestamps |
| Status indicators | Labels + icons alongside color (color alone never distinguishes states) |
| Timezone | Default: `Asia/Kolkata` — always visibly labeled; expanded events show UTC |
| Branding | "OneCase" text mark — no invented AICTE logos |

---

## 3. Officer Authentication Screen

**Route:** `/officer/login`

Visual treatment:
- Black background
- White dot animation (Three.js canvas — static fallback for reduced motion / no WebGL)
- Centered dark card (~400px wide) with subtle border
- Full-width buttons

Content:
```
Brand:       "OneCase"
Heading:     "Officer sign in"
Description: "Access your authorized bureau workspace and case records."
Fields:      Email (labeled) + Password (labeled, visibility toggle)
Action:      "Sign in" button — working backend call
States:      Generic failure feedback | Submitting spinner | Session-expiry message
```

**Removed from source template:** Vercel copy, consumer social-login buttons, public sign-up link — accounts are provisioned by an authorized administrator only.

**Accessibility:** Mobile gutters and scrollable viewport; on-screen keyboard must not obscure the form. Decorative canvas hidden from assistive technology; cannot intercept input.

---

## 4. Dashboard

**Route:** `/dashboard`

Layout: Collapsible sidebar + sticky header + 4 KPI cards + wide trend chart + 2 lower cards.

### Header
- Authenticated officer name + bureau
- Institution/case search
- Persistent notifications bell
- Profile + logout

### Filters
- Bureau | Institution | Region | Category | Date period
- Stored in URL (shareable)
- Applied scope shown with freshness timestamp

### KPI Cards

| Card | Metric | Source |
|------|--------|--------|
| 1 | Total complaints | PRD definition — receipt-cohort filtered |
| 2 | Active complaints | Not disposed |
| 3 | Overdue complaints | Active + `due_at < now` |
| 4 | Overlap pairs awaiting review | Pending human review — **counted as pairs** |

Each card clicks through to an equivalent scoped case/pair list. **No fabricated deltas.**

### Trend Chart

- Title: "Complaints received and disposal events"
- 8-week view: dashed received series + filled disposal series
- Labeled: event-period scope, weekly boundaries
- Accessible summary/table alternative
- True zero vs. failed request clearly distinguished

### Lower Cards

**Cases requiring attention:**
- Reference | Institution | Category | Status | Bureau/officer | Next action | Due date
- "Deadline window elapsed" progress bar — only shown when a valid origin + due date exist
- Overdue duration shown separately
- **No fictional complaint-completion percentage**

**Recent case actions:**
- Real server-recorded events: actor | action | case reference | timestamp
- Permission-safe detail links
- Same event source as case history

---

## 5. Complaint Views

### Complaint List

Columns: Reference | Institution | Category | Status | Owner | Receipt date | Deadline condition

Search: Reference | Institution name | Verified AICTE identifier

Filters + pagination: **server-side**

### Complaint Detail

Header: Reference | Status | Institution link | Current bureau/officer

Body sections:
1. **Overview** — category, description, priority, dates
2. **Actions/History** — chronological event log
3. **Evidence** — attachment list with download (authorized only)
4. **Related cases** — overlap pairs with current review state

Next action + due date visible near owner information.

### Complaint Registration

Form fields:
- Institution picker (search-based, canonical record only)
- Category | Description | Receipt date | Priority
- Accountable owner (bureau + officer)
- Applicable deadline (only under identified rule or authorized decision)

Behaviors:
- Validation explained beside each field
- Double-submission prevented (idempotency key)
- Focus jumps to first invalid field on submit error
- Saved case immediately shows permanent reference

### Institution Detail

- Verified identity prominently shown
- Unverified identifiers marked
- Permitted complaint history across bureaus
- **Never implies that multiple complaints prove misconduct or duplication**

---

## 6. Overlap Review Screen

**Route:** `/overlaps/:id`

Layout: Side-by-side on desktop | Stacked on mobile

Each side shows: Institution identity | Description | Category | Incident period | Bureau | Owner | Current actions

Evidence panel (expandable):
- Label: "Possible overlap — review required"
- Semantic retrieval cosine score
- Cross-Encoder relevance signal (normalized, labeled — NOT "probability of duplication")
- Structured evidence (category agreement, shared terms, verified references)
- Final hybrid score H + triage band (high/uncertain)
- Model/scoring bundle version
- Evaluated complaint revisions
- Whether long text was truncated or chunked

Matching processing states shown: retrieving | reranking | scoring | completed | failed

**Actions:**
- "Mark related" (requires mandatory reason + server permission check)
- "Mark unrelated" (requires mandatory reason + server permission check)
- Leave as "pending" when evidence is insufficient

Previous decisions are preserved and shown. **Original cases never modified by a review decision.**

---

## 7. Transfer Interaction

Implemented as a **case-detail dialog or sheet** (not a separate page):

- Current owner displayed
- Receiving bureau + officer picker (invalid recipients disabled)
- Reason field (required)
- Concise confirmation summary
- Submit against the displayed complaint version (optimistic concurrency)

**States:**
- Success: committed new owner + recorded event shown
- Stale conflict: explanation + request to refresh before resubmitting
- Recipient acknowledgement: appears as a separate history item

**No intermediate state may imply the case has no owner.**

---

## 8. SLA and Deadline Presentation

- On-track | due-soon | overdue shown as **deadline condition** (distinct from complaint status)
- Deadline details: applicable rule | timezone | business calendar | holidays | recorded pause periods
- A pause requires a permitted action + reason — status alone does NOT pause the clock
- Demo rules labeled visibly as "Illustrative"

### Work Queue / Attention List

Sort order (descending):
1. Urgency band: overdue → due soon → on track
2. Assigned priority
3. Earliest valid due date (missing dates last)
4. Oldest receipt
5. Stable case ID

**Bottleneck reason badges** shown on cases with flags:
- Long assignment acknowledgement wait
- Repeated transfers
- Bureau overdue backlog

---

## 9. Expandable Action Logs

**Route:** `/audit-logs`

| Original Template Field | OneCase Presentation |
|------------------------|---------------------|
| Service | Bureau/cell |
| Message | Action summary |
| HTTP status | Action outcome: succeeded / failed / denied |
| Duration | Case age at action (only if derived from recorded dates) |
| Expanded message | Authorized reason, change details, transfer/review context |
| Tags | Recorded event/category labels |

Row columns: Date/time | Case reference | Bureau | Actor | Summary | Severity | Outcome

Expanded fields: Safe before/after values | Reasons | Actor snapshot | UTC timestamp

**Never expose:** Secrets or unrestricted complaint details in expanded views.

### Filters

- Date | Case | Institution | Actor | Bureau | Event type | Severity | Outcome
- OR within a category; AND across categories
- Facets and counts derived from authorized backend scope (not just loaded page)
- Stable cursor pagination + server sorting

**Accessibility:**
- One expanded row at a time
- Stable event keys, `aria-expanded`, `aria-controls`
- Links outside row-toggle buttons
- Mobile: filter sheet + stacked rows
- Respect reduced motion; cap animation stagger delays

---

## 10. Common Feedback States

| State | Required Behavior |
|-------|------------------|
| Loading | Layout-preserving skeleton + meaningful status label |
| Empty | Explain absence of records + show permitted next action |
| No matches | Offer clear filters — no invented sample rows |
| Error | Preserve context + offer retry |
| Stale | Retain data with visible last-updated warning |
| Forbidden | Concise access message — no leaked protected content |
| Conflict | Refresh current state + require review before resubmit |
| Processing | Distinguish queued matching from completed "no suggestions" |

---

## 11. Accessibility Requirements

Target: **WCAG 2.2 AA** — verified, not just claimed from design.

- Visible keyboard focus on all interactive elements
- Descriptive labels on all form controls
- Full keyboard navigation (forms, dialogs, transfers, reviews)
- Dialog focus management: focus trap on open, focus return on close
- Non-color indicators for all states and severity levels
- Reduced motion support
- Readable contrast ratios
- No page-level horizontal overflow
- Icon-only controls with accessible names
- Status announcements that do not repeatedly interrupt screen readers

---

## 12. Acceptance Checklist

- [ ] Core journey works through actual APIs with database persistence
- [ ] No generic/placeholder content, random counts, or unimplemented links remain
- [ ] 360px mobile, 768px tablet, 1440px desktop layouts verified
- [ ] Short viewport + on-screen keyboard tested
- [ ] Browser zoom tested
- [ ] Sign-in without WebGL verified (static fallback)
- [ ] Reduced-motion history verified
- [ ] Keyboard-only transfer and review verified
- [ ] Accessible chart alternatives present
- [ ] Dashboard counts and drill-downs match PRD definitions
- [ ] Restricted fields absent from API responses and UI
- [ ] All visible actions have implemented behavior + correct loading/failure states
- [ ] Required semantic retrieval, Cross-Encoder, hybrid triage, and human decision states represented
- [ ] TF-IDF-only run is NOT labeled as the completed target algorithm
