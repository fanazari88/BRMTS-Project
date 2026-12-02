# Security Assessment Plan (SAP) — Blue Ridge Medical Telehealth System (BRM-TS)

## 1. Assessment Objective & Scope
This Security Assessment Plan (SAP) defines the Independent Verification and Validation (IV&V) assessment methodology for the **Blue Ridge Medical Telehealth System (BRM-TS)** across the `brmprod` Microsoft Azure Gov environment and integrated on-premises VMware infrastructure.

- **Assessment Standard:** NIST SP 800-53 Rev. 5 (High Baseline) and NIST SP 800-53A assessment procedures
- **Regulatory Alignment:** HIPAA Security Rule, 42 CFR Part 2 (confidentiality/consent controls for substance use and behavioral health records), and FIPS 199 High impact requirements
- **Assessed Control Set (15 Controls):** `AC-2`, `AC-3`, `AU-2`, `AU-6`, `CM-6`, `CM-7`, `IA-2`, `IR-4`, `IR-6`, `SC-7`, `SC-8`, `SC-12`, `SC-13`, `SI-4`, and `SI-7`

## 2. Assessment Methods (NIST SP 800-53A)
- **Examine:** Review SSP narratives, RBAC/ABAC matrices, firewall rulebases, Terraform/IaC templates, SIEM/SOAR configurations, cryptographic module validations, and incident/continuity procedures.
- **Interview:** Conduct structured sessions with the ISSO, Privacy Officer, Cloud/Infrastructure Engineers, SOC/Incident Response leads, and Clinical Operations representatives.
- **Test:** Execute targeted verification checks across authentication flows, network segmentation rules, log ingestion/alerting, vulnerability/configuration posture, and artifact integrity checks.

## 3. Assessment Schedule & Rules of Engagement
- **Preparation & Scoping:** Baseline control mapping, evidence request list, and authorization boundary verification prior to active testing.
- **Execution Window:** Staggered non-disruptive testing across non-production and production-aligned telemetry/configurations during approved maintenance windows.
- **Reporting & Remediation Hand-Off:** Document control satisfaction status, observed weaknesses, severity ratings, and actionable POA&M recommendations.
