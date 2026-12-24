# R-003 Access Review — Front Desk, Medic, and Billing

> **Fictional portfolio record.** Lone Star Occupational Health Clinic is not a real
> clinic. This review is a documentation example for the `R-003` scenario: a front
> desk clerk can open clinical notes while booking patient `PT-002`.

## Scope and method

- **Risk:** `R-003` — front desk clerk can open clinical notes while booking
  `PT-002`.
- **Related risk:** `R-002` — staff share one EHR login during a busy shift.
- **Reference:** 45 CFR § 164.308(a)(4) (access management) and § 164.312(a)(1)
  (access control).
- **Review date:** 2026-12-24
- **Reviewer:** Privacy Officer
- **Method:** Review role assignments and a sample of EHR access for three roles;
  confirm that booking, clinical documentation, and billing functions are separated
  according to job duty. Test whether a front desk user can open clinical notes
  while scheduling.

## Role-based access review

| Role | Systems / data in scope | Current access | Least-privilege expectation | Finding | Remediation | Owner / due |
| --- | --- | --- | --- | --- | --- | --- |
| Front Desk | EHR scheduling/demographics, patient log, fax; paper intake | Booking, demographics, patient log, and clinical-note access (can open notes while booking) | Scheduling, demographics, and patient log only; no clinical-note access unless explicitly delegated and approved | **R-003 finding:** front desk can open clinical notes while booking `PT-002`, exceeding job duty | Remove clinical-note access; retain scheduling/demographics/patient-log access; document any exception with approval and review date | Clinic Manager / Privacy Officer — 2027-01-15 |
| Medic | EHR clinical notes, orders, medication list, paper encounter forms | Full clinical access for assigned patients; paper encounter documentation | Clinical access needed for assigned patients; minimum necessary and break-glass only for emergencies | No finding; access supports care | Re-certify annually; review assigned-patient scope; retain access log | Clinic Manager — annual, next 2027-01-31 |
| Billing | EHR scheduling/insurance/claims, billing workspace, limited encounter data | Claims, insurance, and billing data; no clinical-note access | Billing/claims data only; no clinical notes unless required for a specific, approved task | No finding for `R-003`; verify minimum necessary | Confirm billing role does not include clinical-note access; annual review | Privacy Officer / Billing Lead — annual, next 2027-02-28 |
| Shared login (cross-cutting, `R-002`) | EHR and clinical systems | Staff share one EHR login during busy shifts | Unique user account for each staff member; shared logins prohibited | **R-002 finding:** shared login prevents individual accountability and audit attribution | Create unique accounts; disable shared login; monthly audit-log review; update onboarding/offboarding | IT Lead — 2027-01-31 |

## `PT-002` booking check

Front desk booking for `PT-002` requires scheduling and demographics. It does not
require clinical notes. If a clinical question arises during booking, the front
desk should route the request to the medic or clinician rather than opening the
chart. The access change should make that path explicit in the role's permissions.

## Certification and follow-up

- **Reviewer certification:** Privacy Officer reviewed the role assignments and
  sample access on 2026-12-24.
- **Next review:** Quarterly, per the `R-003` planned treatment. The first
  re-review after remediation is due 2027-02-15.
- **Re-test:** After removing front-desk clinical-note access, test a front-desk
  login for `PT-002` booking and confirm clinical-note access is denied.
- **Audit:** Review EHR audit logs for clinical-note access by front-desk accounts
  during the next monthly review.