# Texas / Proposed-Rule Crosswalk — Lone Star Occupational Health Clinic

> **Fictional portfolio document.** Lone Star Occupational Health Clinic is not a real
> clinic. This crosswalk maps the clinic's fictional risk register to Texas medical
> privacy law and a 2025 Texas EHR bill. It is a documentation example, not legal advice.

## Purpose

Map each risk in `risk-register.csv` to the federal HIPAA reference it already cites,
then identify the Texas statute or proposed 2025 bill provision that is most relevant.
Texas law is not just a copy of HIPAA: H.B. 300 (2011) broadens the definition of
covered entity, adds training and access timelines, and Texas breach notification
rules can apply to organizations outside Texas.

## Sources used

- Texas Health and Safety Code, Chapter 181 (Medical Records Privacy), including
  Sections 181.001, 181.004, 181.101, 181.102, and 181.154:
  https://statutes.capitol.texas.gov/docs/HS/htm/HS.181.htm
- Texas HHS, HIPAA and Privacy Laws:
  https://www.hhs.texas.gov/regulations/legal-information/hipaa-privacy-laws
- HIPAA Journal, "What are the HIPAA Laws in Texas? - Updated for 2026" (Jan. 19, 2026):
  https://www.hipaajournal.com/hipaa-laws-in-texas/
- C.S.H.B. 4503 (89th Legislature, R.S.), analysis, effective September 1, 2025:
  https://capitol.texas.gov/tlodocs/89R/analysis/pdf/HB04503H.PDF
- DSHS HIPAA Security Rule / Texas data security training materials:
  https://irstore.blob.core.windows.net/materials/a245cbb9-4688-4bb3-8c30-e8c3e01d2bef.pdf

Last verified: 2026-12-24.

## Crosswalk

| Risk | HIPAA reference | Texas reference | Texas requirement / note | Clinic action |
| --- | --- | --- | --- | --- |
| R-001 | 45 CFR 164.310(b); 164.312(a)(2)(iii) | Tex. Health & Safety Code Sec. 181.101 (training); HIPAA Security Rule administrative/physical safeguards | Texas requires workforce training on privacy and security; HIPAA requires workstation use and automatic logoff safeguards. No Texas-specific auto-lock rule beyond HIPAA. | Auto-lock after short idle time; fast badge/PIN unlock; document training. |
| R-002 | 164.312(a)(2)(i); 164.312(b) | Sec. 181.101 (training); HIPAA Security Rule technical safeguards | HIPAA requires unique user IDs and audit controls; Texas adds training and documentation duties. | Unique accounts; monthly audit-log review; no shared logins. |
| R-003 | 164.308(a)(4); 164.312(a)(1) | Sec. 181.101 (training) | HIPAA requires access management and access control; Texas requires training on privacy and security policies. | Role-based access; quarterly access review; document training and attestations. |
| R-004 | 164.530(c); 164.400-414 | Sec. 181.154 (notice/authorization for electronic disclosure); Texas breach notification (Identity Theft Enforcement and Protection Act) | Texas can apply to organizations outside Texas and defines covered entities more broadly than HIPAA; breach notification rules may still apply. | Preset fax numbers; second-person check; breach assessment procedure; document notification decision. |
| R-005 | 164.308(a)(7) | Sec. 181.101 (training); Sec. 181.102 (consumer access to EHRs within 15 business days) | HIPAA requires contingency planning; Texas adds training and consumer access timelines. No Texas-specific EHR downtime requirement found beyond HIPAA. | Downtime SOP with paper forms and chart reconciliation; six-month drills; document training. |
| R-006 | 164.310(d)(1); 164.312(a)(2)(iv) | Sec. 181.101 (training); Texas breach notification | HIPAA requires device and media controls and encryption; Texas breach notification may apply to electronic breaches. | Full-disk encryption; device inventory; remote wipe; document training and incident response. |
| R-007 | 164.308(a)(5); 164.312(d) | Sec. 181.101 (training within 90 days; retraining after material change; 6-year retention of attestations) | Texas training requirements are more specific than HIPAA: 90-day completion, retraining after material change, signed attestations retained for six years. | MFA; short recurring phishing training; document training and attestations. |
| R-008 | 164.308(a)(3)(ii)(C) | Sec. 181.101 (training) | HIPAA requires termination procedures; Texas requires privacy/security training. | Same-day offboarding checklist; monthly account reconciliation; document training. |
| R-009 | 164.308(b); 164.314(a) | Sec. 181.001 (broader covered entity definition); Sec. 181.004 (compliance with HIPAA Privacy Standards) | Texas extends covered-entity status to many non-HIPAA organizations and requires compliance with HIPAA privacy standards. | Signed BAA before data transfer; yearly vendor review; verify Texas applicability. |
| R-010 | 164.308(a)(7)(ii)(A)-(B) | Sec. 181.101 (training) | HIPAA requires data backup and disaster recovery plans; Texas requires workforce training. | Backup failure alerts; quarterly restore test; offline copy; document training. |

## 2025 Texas EHR bill crosswalk (C.S.H.B. 4503)

C.S.H.B. 4503 (89th Legislature, R.S.) is effective September 1, 2025. It is not a
HIPAA rule, but it adds Texas-specific EHR requirements that a clinic should track.
This is a proposed/2025 bill crosswalk, not an implementation guide.

| Bill provision | Clinic relevance | Notes |
| --- | --- | --- |
| EHRs stored by third-party or cloud computing facilities must be physically maintained in the U.S. or a U.S. territory. | R-010 (backup/restore), R-005 (availability) | Review cloud/EHR vendor hosting and backup locations. |
| EHR information of Texas residents must be accessible only to individuals who require it for treatment, payment, or health care operations. | R-003 (access), R-002 (shared login) | Supports role-based access and least privilege. |
| Covered entities must implement reasonable and appropriate administrative, physical, and technical safeguards to protect confidentiality, integrity, and availability of EHR information. | R-001, R-006, R-007, R-010 | Aligns with HIPAA Security Rule safeguards. |
| Health care practitioners using AI for diagnostic purposes must review AI-created records and disclose AI use to patients. | R-005 (documentation), R-003 (access) | Relevant if the clinic uses AI-assisted documentation or diagnostics. |
| EHR systems for minors must allow a parent or managing conservator/guardian complete and unrestricted access immediately upon request, unless restricted by law or court order. | R-003 (access), R-004 (disclosure) | Access and disclosure workflows must account for minor records. |
| EHRs must include a separate space to document biological sex as observed at birth and any sexual development disorder. | R-005 (documentation) | EHR configuration and documentation standards may need updates. |

## Notes and limits

- Texas law is broader than HIPAA in some areas, especially covered-entity definitions,
  training, consumer access, and breach notification. A clinic should verify which
  provisions apply to its specific operations and vendors.
- This crosswalk is based on public statutes and bill analysis as of 2026-12-24.
  It is a portfolio example and should be reviewed by qualified counsel before use.