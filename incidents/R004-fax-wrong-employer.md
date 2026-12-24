# R-004 Fax Incident — Lab Result Faxed to the Wrong Employer

> **Fictional portfolio incident.** Lone Star Occupational Health Clinic is not a
> real clinic. This is a documentation example for the `R-004` scenario: a lab
> result for patient `PT-003` is faxed to the wrong employer.

## Incident summary

- **Incident ID:** `INC-2026-12-24-001`
- **Date/time:** 2026-12-24, 14:10 (sent); 14:18 (discovery)
- **Risk:** `R-004` — lab result for `PT-003` faxed to the wrong employer.
- **Reference:** 45 CFR § 164.530(c) (privacy safeguards) and §§ 164.400–414
  (breach notification).
- **Affected data:** A lab result for `PT-003`, including the result value and any
  patient identifiers on the fax cover sheet.
- **Wrong recipient:** A former/current employer's fax number, not the intended
  recipient. The recipient's receptionist called the clinic at 14:18.

## Timeline and containment

| Time | Event / action | Owner | Notes |
| --- | --- | --- | --- |
| 14:10 | Lab result faxed to the wrong employer number | Front Desk / Billing | Fax sent from the clinic line; cover sheet included patient name and lab result. |
| 14:18 | Wrong employer's receptionist calls the clinic | Front Desk | Reporter says they received a lab result for `PT-003`. |
| 14:20 | Front Desk notifies Privacy Officer and stops further faxing to that number | Front Desk / Privacy Officer | Confirm no additional faxes were queued to the same number. |
| 14:25 | Privacy Officer contacts the wrong recipient | Privacy Officer | Asks the recipient to confirm receipt, stop further viewing/distribution, and destroy or return the fax without confirmation being copied. |
| 14:35 | Recipient confirms receipt and states the fax was not forwarded | Privacy Officer | Document the response, time, and method. If the recipient cannot confirm, escalate. |
| 14:45 | Preserve evidence: fax log, cover sheet, machine settings, contact list, and queue | Privacy Officer / IT Lead | Do not overwrite logs; note any gaps. |
| 15:00 | Check whether other faxes went to the same number or were sent with the same contact error | Front Desk / Privacy Officer | Document scope; include in the risk assessment. |
| 15:30 | Verify the correct fax number and update the contact/preset list | Front Desk Manager / IT Lead | Use the chart/current employer contact; second-person check for future faxes. |

## Risk assessment

The incident involved protected health information (PHI) — a lab result and patient
identifiers — being disclosed to an unauthorized employer. The assessment should
consider:

- The nature and sensitivity of the PHI (lab result; whether it includes
  identifiable or sensitive findings).
- The unauthorized person and whether they acquired, viewed, or further disclosed
  the information.
- The extent of mitigation: recipient confirmation, destruction/return, and whether
  any copy was retained or forwarded.
- The likelihood of further disclosure or harm.
- Whether the recipient is a business associate or has a separate relationship with
  the clinic; if so, apply the applicable agreement and safeguards.

**Decision path:** Treat the incident as a presumed breach unless the Privacy Officer
documents a low-probability-of-compromise determination based on the factors above.
A recipient confirmation of immediate destruction and no further viewing may support
a lower-risk determination, but it does not automatically eliminate notification
obligation. Consult the Privacy Officer and counsel as needed.

## Notification

If the incident is a breach, notify the affected individual without unreasonable
delay and no later than 60 days after discovery. Notification should include:

- A description of what happened.
- The types of information involved.
- The steps the clinic has taken to contain the incident.
- What the individual can do to protect themselves.
- Contact information for questions.

Determine whether HHS, state, or media notification is required based on the number
of individuals and applicable thresholds. For a single affected individual, document
the HHS/state filing decision; do not assume no filing is required. Keep the
notification letter, delivery proof, and filing evidence in the incident file.

## Corrective actions

| Action | Owner | Due | Success check |
| --- | --- | --- | --- |
| Verify fax numbers against the current chart/contact record before sending | Front Desk / Billing | Every send; training by 2027-01-15 | Second-person check for lab/fax sends; audit sample |
| Add a second-person check for high-risk faxes (lab results, benefits, employment) | Privacy Officer / Front Desk Manager | 2027-01-15 | Checklist; supervisor review sample |
| Use a confidential cover sheet that identifies the document type and privacy notice | Front Desk Manager | 2027-01-15 | Cover-sheet template in use |
| Maintain and test preset fax numbers; remove obsolete numbers | IT Lead | 2027-01-31 | Preset list review; fax test log |
| Review fax machine logs and queued sends after any misdial | Privacy Officer / IT Lead | Ongoing | Incident log follow-up; no repeat misdial |
| Train staff on the fax incident procedure and breach assessment | Privacy Officer | 2027-02-15 | Training roster; knowledge check |

## Closure evidence

- Incident log and timeline
- Recipient contact/destruction confirmation
- Preserved fax logs and cover sheet
- Risk assessment and notification decision
- Notification letters and filing evidence, if required
- Corrective-action completion evidence