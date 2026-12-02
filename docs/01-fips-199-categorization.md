# FIPS 199 System Categorization — Blue Ridge Medical Telehealth System (BRM-TS)

## System Identification
- **System Name:** Blue Ridge Medical Telehealth System (BRM-TS)
- **System Type:** Hybrid telehealth platform integrating on-premises infrastructure with Microsoft Azure Gov cloud services (`brmprod`)
- **System Scope & Care Delivery:** Supports virtual patient care across rural clinics and care models, including family medicine, pediatrics, behavioral health, mobile diagnostics, home health/hospice, and 24×7 telephonic triage
- **Governance Roles:** System Owner / Clinical Operations, Authorizing Official (AO), and Information System Security Officer (ISSO)

## Information Types Processed or Stored
- **Electronic Medical Records (EMR):** Patient diagnoses, lab results, physician notes, prescriptions, and discharge instructions
- **Substance Use and Mental Health Data:** Sensitive behavioral health records protected under **42 CFR Part 2**
- **Health Insurance and Claims Information:** Billing data, insurance carrier details, payment history, and coverage authorizations
- **Personally Identifiable Information (PII):** Patient names, addresses, contact details, and demographic data
- **Telehealth Session Metadata and Recordings:** Audio/video visit records, timestamps, access logs, and stored media files
- **System Logs and Security Events:** Audit logs, authentication/login events, and configuration changes
- **Operational Support and Scheduling Information:** Appointment schedules, triage notes, internal messages, and workflow statuses

## FIPS 199 Impact Ratings & Justification
- **Confidentiality Impact — HIGH:** Unauthorized disclosure of Protected Health Information (PHI), PII, or 42 CFR Part 2 behavioral health and substance use data could cause severe harm, privacy violations, and regulatory non-compliance.
- **Integrity Impact — HIGH:** Clinical decisions depend on accurate EMR, prescription, and diagnostic/lab records; unauthorized modification or corruption could result in serious patient harm.
- **Availability Impact — HIGH:** Extended outages disrupt virtual care across rural service areas with limited healthcare access and can trigger value-based contract penalties when documentation is delayed beyond 48 hours.

## Overall System Categorization
- **Overall FIPS 199 Impact Level:** **HIGH**
- **Regulatory & Framework Alignment:** Aligned with **FIPS 199**, **NIST SP 800-60**, **NIST SP 800-37 (RMF)**, **NIST SP 800-53 Rev. 5**, **HIPAA**, **42 CFR Part 2**, and state telehealth security requirements
```[cite: 1, 4, 9]

4. Click **Commit changes...** (top right) and click **Commit changes** in the pop-up window.

Once `docs/01-fips-199-categorization.md` is committed, let me know and we will do **`docs/02-system-security-plan-overview.md`** next!
