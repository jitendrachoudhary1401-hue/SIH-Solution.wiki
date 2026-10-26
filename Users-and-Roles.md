# Users and Roles

> **Version:** 1.0 | **Date:** 26 October 2026 | This is the **proposed OneCase permission model**, not an official list of AICTE job titles.

---

## 1. Three Distinct Concepts

| Concept | Definition |
|---------|-----------|
| **Stakeholder** | A person or organization involved in a complaint, even without a OneCase account |
| **Designation/membership** | An institutional post or committee appointment recorded with its scope and validity |
| **Application role** | A controlled bundle of operations, further restricted by bureau, region, institution, case, field sensitivity, and time |

---

## 2. Stakeholder Inventory

| Stakeholder | What OneCase Records | Default Application Access |
|-------------|---------------------|---------------------------|
| Student / admission applicant | Affected person, complaint details, references | No officer access merely because a complaint exists |
| Faculty / staff member | Employment-related complaint context, protected evidence | No bureau/committee permission by default |
| Parent / guardian / representative | Represented person, authorization basis, scope, validity | No automatic access to the person's full case history |
| Institution management / principal | Respondent organization/person, requests, replies, compliance evidence | Controlled submission only; no decision-verification rights |
| Institutional grievance committee | Committee type, appointment, members, validity, assigned proceedings | Case/proceeding-specific access only when provisioned |
| Class advisor / warden | Relevant local contact or prior-action actor | No mandatory gateway role or automatic case access |
| University / ombudsperson | Applicable referral/appeal authority and received decision | Scoped participation only per verified route |
| State DTE | Relevant state authority, proceeding/contact reference | Scoped participation only where applicable |
| AICTE PGRC, RB, other bureaus | Internal handling organization, officers, actions, ownership | Role and bureau-based access as configured |
| SCSC / EVC / SHC / appellate body | Proceeding, membership reference, recommendation, order | Appointment- and case-bound permissions if using OneCase |
| MoE / other referring organization | Referral origin, destination, correspondence, source reference | No system-wide access by virtue of being a source |
| CSS / CPGRAMS / other portal | Source system and original reference, receipt and referral timestamps | A portal is a channel, not a human role |

---

## 3. Application Roles

### R1 — Intake / Bureau Officer

**Purpose:** Receive, maintain, and act on assigned or bureau-permitted cases.

**May:**
- Register cases, select verified institutions, record source references
- Request information, add authorized remarks/evidence
- Maintain next actions and view permitted institutional history
- Receive assignment/deadline alerts
- Perform status transitions where separately granted

**Must NOT:**
- Browse another bureau's restricted records
- Modify finalized event history
- Grant roles to others
- Self-approve a transfer without permission
- Treat a machine suggestion as a confirmed relationship

---

### R2 — Bureau Lead / Case Coordinator

**Purpose:** Maintain accountability and coordinate the bureau's work.

**May:**
- Assign eligible officers; approve/perform authorized transfers
- Review workload/bottleneck flags
- Manage next actions; validate route destinations
- Authorize case packet dispatch within scope
- Record external proceedings

**Must NOT:**
- Override statutory authority
- Invent official deadlines
- Erase assignment history
- Silently reassign based on AI recommendation
- R2 does not automatically include cross-bureau sensitive-data access

---

### R3 — Overlap Reviewer

**Purpose:** Decide whether suggested complaints should be linked as related.

**May:**
- Compare both cases (only when both are authorized)
- Inspect matching evidence (hybrid score, triage band, shared terms)
- Record related/unrelated decisions with mandatory reasons
- Request more information
- Initiate an explicit review correction/re-review

**Must NOT:**
- Automatically merge/dispose cases
- Impose findings of misconduct
- Expose restricted candidate references
- Alter model scores
- Transfer ownership through a relationship decision

---

### R4 — Proceeding Participant / Committee Coordinator

**Purpose:** Support an assigned authorized committee or external-authority proceeding.

**Sub-permissions:**
- **Coordinator:** Prepare notices/packets, record receipt
- **Participating member:** Contribute permitted observations
- **Finalizing authority:** Publish the proceeding's approved report in OneCase

**Requires:** Valid appointment or explicit case grant, permitted proceeding, and field scope.

**Must NOT:**
- Access all institutional complaints merely by being a committee member
- Create legal powers to compel documents beyond the applicable process

---

### R5 — Compliance Verifier / Disposition Officer

**Purpose:** Check evidence and record permitted outcomes.

**May:**
- Inspect assigned compliance items; accept/reject evidence with reason
- Record verified observations
- Dispose/reopen the internal case (when separately permitted with applicable criteria)

**Must NOT:**
- Accept respondent's assertion as verification by default
- Overwrite the order being checked
- Dispose automatically because an SLA expired
- Self-verify (the submitter/respondent cannot verify its own compliance item)

---

### R6 — Senior Monitoring Official

**Purpose:** Monitor permitted bureau/institution/region workload.

**May:**
- View scoped aggregates, overdue/ageing indicators, pending review indicators
- View approved reports

**Must NOT:**
- Obtain hidden complaint details through counts, facets, downloads, or drill-downs
- Monitoring access is NOT an implicit decision-making or sanctioning permission

---

### R7 — Auditor

**Purpose:** Inspect accountability evidence within an approved audit scope.

**May:**
- Read permitted action history, assignment/transfer records
- Read policy revisions, score/review provenance, compliance/disposition reasons
- Export (separate, audited permission)

**Must NOT:**
- Change case outcomes, review decisions, model evidence, or audit history
- Access to personal/financial documents must be minimized and explicitly justified

---

### R8 — System Administrator

**Purpose:** Manage the application — not decide complaint merits.

**May:**
- Provision/deactivate accounts; assign approved roles/scopes
- Revoke sessions; configure approved policies
- Monitor failed jobs; maintain operations

**Must NOT:**
- Receive case-content visibility by default
- Self-authorize a grievance decision
- Impersonate an external authority
- Delete audit events through normal application controls

---

### Machine Service — Worker

**Purpose:** Runs matching, deadline calculations, deduplicated notifications, and operational scans.

**May:** Write machine evidence and system events.

**Must NOT:** Make human overlap decisions, approve compliance, impose sanctions, or grant user permissions.

---

## 4. Permission Matrix

`Scoped` = explicit backend permission + valid object/field scope. It does NOT mean every holder can perform that action everywhere.

| Operation | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
|-----------|----|----|----|----|----|----|----|----|
| Register complaint | Scoped | Scoped | No | No | No | No | No | No |
| Read case detail | Scoped | Scoped | Both compared cases | Assigned proceeding | Assigned verification | Separate grant | Audit scope | No default |
| Add case action/evidence | Scoped | Scoped | Review note only | Proceeding only | Verification only | No | No | No |
| Assign/transfer internal owner | Sep. grant | Scoped | No | No | No | No | No | No |
| Confirm/reject overlap | No | Sep. reviewer grant | Scoped | No | No | No | No | No |
| Prepare proceeding packet | Sep. grant | Scoped | No | Coordinator grant | No | No | No | No |
| Finalize proceeding report | No | No | No | Finalizer grant | No | No | No | No |
| Verify compliance | No | Sep. verifier grant | No | No | Scoped | No | No | No |
| Dispose/reopen | Sep. grant | Sep. grant | No | No | Sep. grant | No | No | No |
| View dashboard | Scoped | Scoped | Review scope | No default | Assigned scope | Approved scope | Audit scope | Operational only |
| Read broad audit history | No | Sep. grant | Own review scope | Own proceeding scope | Own verification scope | No default | Scoped | Security/ops only |
| Manage accounts/scopes | No | No | No | No | No | No | No | Admin scope |

---

## 5. Access Decision Logic

```
Allow operation ONLY IF:
  session is valid AND account is active
  AND effective role grants the operation
  AND bureau/region/institution/case scope permits it
  AND appointment/case grant remains valid (where required)
  AND requested fields/documents are permitted
  AND conflict/separation constraints are satisfied
  AND expected object revision and workflow transition are valid

Otherwise: DENY and record an appropriate safe event
```

> ⚠️ **Apply the decision BEFORE serialization, aggregation, search facets, pair counts, document download, and export.** Hiding a UI button is insufficient.

---

## 6. Access Acceptance Tests

1. Changing a case ID or attachment ID cannot bypass bureau/field scope
2. A reviewer cannot view a pair unless both cases are permitted
3. A committee participant loses access after grant/appointment expiry or recusal
4. A respondent cannot verify its own evidence or close the case
5. An administrator can disable an account without reading its complaint documents
6. An executive cannot infer restricted details through counts, facets, or drill-downs
7. A worker cannot record a human-confirmed relationship or compliance approval
8. Combined roles remain subject to case-specific conflicts and separation constraints
9. External referral leaves the internal owner intact until a valid transfer transaction
10. Permission changes and sensitive operations produce safe append-only events

---

## 7. Required Identity and Grant Records

- User ID, display name, account state, and verified login identity
- Role assignments, approving actor, validity, and reason
- Organization/bureau/region membership with effective periods
- Institution/committee designation and appointment reference (separate from application role)
- Case/proceeding/field grants with expiry and revocation events
- Representation basis and permitted communication scope for external representatives
- Conflict/recusal record and competent approval of replacement where needed
