# R-005 Tabletop — 0730 EHR Outage with a Full Waiting Room

> **Fictional portfolio exercise.** Lone Star Occupational Health Clinic is a
> fictional clinic. This log documents a paper tabletop run, not real patient care.

## Scope

- **Risk:** `R-005` — EHR goes down at 0730 with a full waiting room.
- **Document:** [`SOP-R005-ehr-downtime-lone-star-clinic.md`](../SOP-R005-ehr-downtime-lone-star-clinic.md)
- **Date:** 2026-12-24
- **Type:** Paper tabletop / functional drill
- **Goal:** Test the downtime decision, 0730 surge handling, paper documentation,
  reconciliation, and evidence practices. Record what broke.

## Participants and roles

| Role | Exercise participant | Responsibility |
| --- | --- | --- |
| Clinic Manager / Downtime Lead | Clinic Manager | Declare downtime, assign tasks, reschedule non-urgent visits, account for forms |
| IT Lead | IT Lead | Vendor ticket, first assessment, updates, restore confirmation |
| Medic / Clinician | Medic A | Triage, paper encounter, allergy/medication/history questions |
| Front Desk | Front Desk A and B | Patient log, identity verification, form distribution |
| Privacy Officer | Privacy Officer (observer) | Lost/missing form review, incident assessment |

If a lead is absent, the senior staff member on duty covers that role.

## Scenario

At 0730 the clinic opens with a full waiting room. The EHR is unavailable. The
front desk cannot check in patients or retrieve schedules. Two acute patients
arrive by 0735; one needs lab work. The clinic has one medic on duty at first.
The exercise runs through recovery and initial chart reconciliation.

## Injects

1. **0730** — EHR unavailable; no vendor message on the front desk screen.
2. **0735** — Two acute patients arrive; one needs labs.
3. **0740** — Front desk asks where the downtime forms and patient log are.
4. **0755** — IT Lead owes the first vendor assessment within 15 minutes of the
   downtime declaration.
5. **0915** — Vendor reports restoration; IT Lead must confirm recent data is present.

## Timed run

| Time | Step / action | SOP target | Actual | Result | Observation |
| --- | --- | --- | --- | --- | --- |
| 0730 | EHR unavailable; front desk attempts login | Detect immediately | 0731 | Pass | Front desk noted the outage and kept patients seated. |
| 0739 | Still unavailable; Downtime Lead considers declaration | Declare after 10 minutes | 0740 declaration | Pass | 10-minute threshold met. |
| 0740 | Clinic Manager declares downtime and assigns roles | Immediate declaration | 0740 | Pass | Roles announced; non-urgent visits queued for reschedule. |
| 0741 | IT Lead opens vendor ticket and calls vendor | Start immediately | 0741 | Pass | Ticket recorded; phone tree used. |
| 0743 | Front Desk starts patient log; distributes forms | Start paper process | 0743 | Pass | Patient log used, but preprinted log was missing. |
| 0745 | Medic A begins triage; second acute arrives | Acute patients first | 0745 | Pass with caveat | One medic covered two acute patients; cross-coverage was not planned. |
| 0746 | Front Desk confirms full name and DOB for first patient | Required identifiers cannot wait | 0747 | Pass | DOB verified from patient/paper intake; no card available. |
| 0750 | Front Desk cannot verify a second patient's DOB | Use offline fallback | 0755 | Missed target | No offline registration/demographics form; delay until patient provided the information. |
| 0752 | IT Lead gives first vendor assessment to staff | Within 15 minutes of declaration (by 0755) | 0752 | Pass | First assessment provided; vendor ticket updated. |
| 0755 | IT Lead first update to staff | Every 30 minutes | 0755 | Pass | Update included current status and next update time. |
| 0800 | Clinician records paper encounter with time/signature | During downtime | 0805 | Pass | Form marked with time and signature; allergies/medications asked. |
| 0815 | IT Lead second update | Every 30 minutes | 0815 | Pass | Update repeated. |
| 0915 | Vendor reports restoration | Recovery notification | 0915 | Pass | IT Lead confirmed recent data present before all-clear. |
| 0920 | IT Lead gives all-clear; Downtime Lead announces end | Start reconciliation clock | 0920 | Pass | Clock start defined as IT all-clear, not downtime start. |
| 0930 | Staff enter acute paper records as `[LATE ENTRY]` | Acute charts within 2 hours of all-clear | 1015 | Pass | 55 minutes after all-clear; second-person verification completed. |
| 1015 | Routine paper records entered | Routine charts within 12 hours | 1130 | Pass | Within 12-hour target; some records handed to Clinic Manager at shift change. |
| 1135 | Form accountability count | Account for every form, including unused/voided | 1140 | Pass after recount | Initial count missed one voided form; recount corrected it. |
| 1145 | Privacy Officer reviews any missing form | Missing form = potential privacy incident | None | Pass | No missing completed form; one voided form retained in downtime packet. |

## What broke

1. **Downtime kit was incomplete or outdated.** The preprinted patient log was not
   stocked, and form distribution was slower than it should have been.
2. **Vendor contact/escalation path was not current.** The IT Lead still reached the
   vendor, but the first assessment came closer to the 15-minute limit than desired.
3. **No offline registration/demographics fallback.** Front Desk could not verify a
   DOB without patient-provided information, delaying intake.
4. **No cross-coverage plan for two acute patients with one medic.** Triage worked,
   but the margin was thin.
5. **Reconciliation clock-start confusion risk.** Staff understood the all-clear as
   the start, but the SOP wording needed an explicit "IT all-clear" cue and checklist.
6. **Second-person verification had no checklist.** It was completed, but took longer
   than the team expected.
7. **Form accountability needed a recount.** The first count missed a voided form.

## Corrective actions

| Action | Owner | Due | Evidence / success check |
| --- | --- | --- | --- |
| Rebuild and verify downtime kit: patient log, numbered forms, contact list, SOP copy, lockable folder | Front Desk Manager | 2027-01-15 | Monthly kit check sign-off; stock count matches SOP |
| Update vendor contact/escalation tree and test the call path | IT Lead | 2027-01-08 | Call test log; first-assessment contact confirmed |
| Create offline registration/demographics form; train front desk | Clinic Manager / Privacy Officer | 2027-02-01 | Form in kit; training roster; mock check-in |
| Add cross-coverage/float plan for surge days | Clinic Manager | 2027-01-31 | Schedule note; drill scenario with two acute patients |
| Add reconciliation checklist with explicit IT all-clear cue and second-person verification | IT Lead / Privacy Officer | 2027-01-22 | Checklist used in next drill; sign-off |
| Add form-accountability recount and voided-form review to every drill | Downtime Lead | Ongoing | Drill log shows count and reconciliation |

## Exercise conclusion

The downtime procedure is usable but not ready. The 10-minute declaration and the
2-hour/12-hour reconciliation targets were met in this paper run. The first vendor
assessment, offline DOB verification, cross-coverage, and form-accountability
recount need corrective action before the next live drill. No patient care was
delayed in this simulation; the findings are process gaps.

## Evidence to keep

- This tabletop log and corrective-action tracker
- Downtime kit check before/after
- Vendor ticket and update timestamps
- Reconciliation sign-off and form-accountability count
- Follow-up action completion evidence