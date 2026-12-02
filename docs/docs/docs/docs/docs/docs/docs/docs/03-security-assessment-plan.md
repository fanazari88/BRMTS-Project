# Security Assessment Plan (SAP) — Blue Ridge Medical Telehealth System (BRM-TS)

## 1. Assessment Scope & System Context
This Security Assessment Plan (SAP) covers the hybrid **Blue Ridge Medical Telehealth System (BRM-TS)** environment across on-premises VMware infrastructure and the `brmprod` Microsoft Azure Gov subscription, with focus on clinical data transit, endpoint posture, and microservices architecture[cite: 1].

- **System Categorization:** High-impact hybrid telehealth platform processing Protected Health Information (PHI), behavioral health records (**42 CFR Part 2**), and Personally Identifiable Information (PII) to support critical, life-safety rural healthcare delivery[cite: 1]
- **Control Baseline (15 Controls):** `AC-2`, `AC-3`, `AU-2`, `AU-6`, `CM-6`, `CM-7`, `IA-2`, `IR-4`, `IR-6`, `SC-7`, `SC-8`, `SC-12`, `SC-13`, `SI-4`, and `SI-7` from the **NIST SP 800-53 Rev. 5 High Baseline**[cite: 1]

## 2. Assessment Methodology (NIST SP 800-53A Hybrid Approach)
- **Examine:** Review SSP documentation, Azure configuration snapshots, and infrastructure/audit logs[cite: 1]
- **Interview:** Conduct structured interviews with the System Owner, ISSO, and Azure Cloud Administrator[cite: 1]
- **Test:** Perform technical verification using Splunk log analysis, Cisco ISE posture validation, and automated Azure security checks[cite: 1]

## 3. Test Procedures
1. **Configuration Review:** Validate Azure Kubernetes Service (AKS) and SQL settings against the defined hardening baseline[cite: 1]
2. **Audit Logging Review:** Inspect Splunk indexers for log completeness across on-premises and cloud sources[cite: 1]
3. **Encryption Verification:** Confirm TLS 1.3 enforcement for internal services and TLS 1.2+ for external patient endpoints[cite: 1]
4. **Access Review:** Audit Azure Privileged Identity Management (PIM) and Active Directory group memberships for privileged roles[cite: 1]

## 4. Assessment Schedule (14-Day Plan)
- **Days 1–3:** Documentation review and interview kickoff[cite: 1]
- **Days 4–6:** Technical configuration audit[cite: 1]
- **Days 7–10:** Stakeholder interviews[cite: 1]
- **Days 11–14:** Security Assessment Report (SAR) development and Plan of Action and Milestones (POA&M) drafting[cite: 1]

## 5. Evidence Collection Strategy & Verification Test Cases
Evidence gathered during assessment includes configuration snapshots/screenshots, redacted Splunk log exports, interview notes, and policy records stored in the project evidence repository[cite: 1].

- **`AC-2` Test Case:** Verify that accounts for terminated clinical staff are disabled within 24 hours of notification in Azure AD[cite: 1]
- **`SC-8` Test Case:** Perform packet capture analysis to verify that traffic between the TeleVisit Gateway and AKS microservices enforces mTLS/TLS 1.3[cite: 1]
- **`AU-2` Test Case:** Simulate a failed login attempt on a clinical endpoint and confirm the corresponding event appears in the Splunk indexer[cite: 1]
- **`CM-6` Test Case:** Review Terraform Infrastructure-as-Code (IaC) templates for AKS clusters to verify OPA Gatekeeper policies block unauthorized image deployments[cite: 1]
- **`SI-7` Test Case:** Verify that the CI/CD pipeline enforces Trivy container scanning and blocks pull request merges when critical vulnerabilities are detected[cite: 1]
