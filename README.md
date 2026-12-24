# Lone Star Occupational Health Clinic — HIPAA/GRC Portfolio

> **Fictional portfolio notice.** Lone Star Occupational Health Clinic, its patients,
> staff, and incidents are fictional portfolio examples created to demonstrate
> HIPAA/GRC documentation. This is not a real clinic, a real breach, or legal advice.

## Purpose

This repository shows a small occupational health clinic's HIPAA Security Rule and
privacy documentation for a fictional 10-staff clinic. It covers a risk register, an
EHR downtime SOP, and the governance artifacts that connect the two.

The clinic's risk register is the current starting point. The R-005 SOP is a draft
v0.1 designed for the `R-005` scenario: an EHR outage at 0730 with a full waiting
room.

## Repository contents

| Path | What it contains |
| --- | --- |
| `risk-register.csv` | 10 risks with HIPAA references, inherent likelihood/impact/score/rating, assumed current controls, planned treatment, and owners. |
| `SOP-R005-ehr-downtime-lone-star-clinic.md` | Draft v0.1 EHR downtime SOP for `R-005`, covering roles, the 10-minute declaration trigger, the 0730 walk-in surge, paper documentation, chart reconciliation, form accountability, testing, and evidence. |
| `exercises/R005-ehr-downtime-tabletop.md` | Paper tabletop run for the 0730 outage, with timed steps, what broke, and corrective actions. |
| `access-reviews/R003-access-review.md` | Role-based access review for front desk, medic, and billing, plus the shared-login finding. |
| `crosswalks/texas-hipaa-crosswalk.md` | Maps each risk to its HIPAA reference, the relevant Texas Health and Safety Code provision, and a 2025 Texas EHR bill crosswalk. |

## Top risks

Scores use the register's 1–5 likelihood × 1–5 impact scale. The full register is
in `risk-register.csv`.

| ID | Scenario | L | I | Score | Rating | Planned treatment (summary) |
| --- | --- | ---: | ---: | ---: | --- | --- |
| R-007 | Staff member enters an EHR password on a phishing page | 4 | 5 | 20 | High | MFA and short recurring phishing training |
| R-001 | Medic leaves a charting session open on a shared workstation | 4 | 4 | 16 | High | Auto-lock after short idle time; fast badge/PIN unlock |
| R-002 | Staff share one EHR login during a busy shift | 4 | 4 | 16 | High | Unique accounts; monthly audit-log review |
| R-006 | Unencrypted laptop is lost after an on-site driver screening | 3 | 5 | 15 | High | Full-disk encryption; device inventory; remote wipe |
| R-010 | Backups fail silently and a restore is needed after ransomware | 3 | 5 | 15 | High | Backup failure alerts; quarterly restore test; offline copy |
| R-005 | EHR goes down at 0730 with a full waiting room | 3 | 4 | 12 | Medium | Downtime SOP with paper forms and chart reconciliation |
| R-004 | Lab result for PT-003 is faxed to the wrong employer | 3 | 4 | 12 | Medium | Preset numbers; second-person check; breach assessment procedure |
| R-008 | Departed employee still has an active account | 3 | 4 | 12 | Medium | Same-day offboarding checklist; monthly account reconciliation |
| R-009 | Billing vendor receives patient data with no BAA | 2 | 5 | 10 | Medium | Signed agreement before data transfer; yearly vendor review |
| R-003 | Front desk clerk can open clinical notes while booking PT-002 | 3 | 3 | 9 | Medium | Role-based access; quarterly access review |

## R-005 and the downtime SOP

`R-005` is linked to
[`SOP-R005-ehr-downtime-lone-star-clinic.md`](SOP-R005-ehr-downtime-lone-star-clinic.md).

The SOP is built around the clinic's real workflow pressure: at 0730 a full waiting
room means acute patients must be seen first, but identity verification still
cannot wait. It specifies:

- **Declaration:** EHR unusable for 10 minutes during clinic hours, or immediately
  for suspected ransomware/compromise.
- **Roles:** Clinic Manager as Downtime Lead, IT Lead, medic/clinician, front desk,
  and Privacy Officer, with senior-staff coverage if a lead is absent.
- **Paper process:** numbered encounter/medication/lab-order forms, a patient log,
  face-down or locked storage, and no reliance on memory for allergies, medications,
  or history.
- **Reconciliation:** `[LATE ENTRY]` with original time of care; acute charts within
  2 hours and routine charts within 12 hours from the IT all-clear; second-person
  verification; form accountability; locked retention; no shredding after data entry.
- **Testing:** six-month drills with mock patients, yearly review, review after every
  real downtime, and recorded follow-up actions.

The SOP's time limits are clinic policy, not HIPAA requirements. It references
45 CFR § 164.308(a)(7) and emergency mode operation.

## Status

- Risk register: complete for this fictional scenario.
- R-005 SOP: draft v0.1.
- R-005 tabletop: complete paper run; findings and corrective actions documented.
- R-003 access review: complete for front desk, medic, and billing, plus the
  shared-login finding.
- R-004 fax incident: complete containment/assessment/notification example.
- Texas/proposed-rule crosswalk: complete, mapping each risk to HIPAA and Texas
  Health and Safety Code Chapter 181, plus a C.S.H.B. 4503 (2025) EHR crosswalk.