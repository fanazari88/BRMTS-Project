# System Security Plan (SSP) Overview — Blue Ridge Medical Telehealth System (BRM-TS)

## 1. System Boundary & Architecture
- **Authorization Boundary:** Covers the end-to-end telehealth application stack, hybrid cloud infrastructure, identity providers, and clinical data repositories.
- **Cloud Environment (`brmprod`):** Hosted in **Microsoft Azure Government** (FedRAMP High / HIPAA compliant), utilizing Azure Virtual Networks (VNets), Azure Kubernetes Service (AKS) for microservices, Azure SQL Managed Instance (TDE-enabled), and Azure Key Vault for cryptographic key management.
- **On-Premises Environment:** Hosted within hardened **VMware vSphere** clusters at primary and secondary data centers, connected to Azure Gov via redundant **IPsec Site-to-Site VPN** and **ExpressRoute** circuits.
- **External Interconnections:** HL7/FHIR API integrations with regional Health Information Exchanges (HIEs), e-prescribing networks, and third-party insurance clearinghouses over mutual TLS (mTLS 1.2/1.3).

## 2. Roles & Responsibilities (RACI Summary)
- **Authorizing Official (AO):** Accepts residual operational risk and grants/revokes Authority to Operate (ATO).
- **System Owner (Clinical Operations):** Oversees system budget, clinical workflow alignment, and operational availability.
- **Information System Security Officer (ISSO):** Manages continuous monitoring, security documentation (SSP, POA&M), and compliance with NIST SP 800-53 Rev. 5, HIPAA, and 42 CFR Part 2.
- **Privacy Officer:** Enforces patient consent segmentation for 42 CFR Part 2 substance use disorder (SUD) records and oversees HIPAA Privacy Rule compliance.
- **Cloud & Infrastructure Engineering:** Implements technical security baselines, network segmentation, patch management, and immutable backups.

## 3. Core Control Implementation Summary (NIST SP 800-53 Rev. 5 High Baseline)
- **Access Control & Identification (`AC-2`, `AC-3`, `IA-2`):** Centralized Role-Based Access Control (RBAC) and Attribute-Based Access Control (ABAC) integrated with Entra ID (Azure AD) Gov; phishing-resistant FIDO2/PIV Multi-Factor Authentication (MFA) enforced for all privileged and remote clinical users.
- **Audit & Accountability (`AU-2`, `AU-6`):** Centralized log aggregation into **Microsoft Sentinel** and **Splunk** with immutable WORM storage, automated alerting on anomalous PHI/42 CFR Part 2 record access, and weekly audit log reviews.
- **Configuration Management (`CM-6`, `CM-7`):** Hardened CIS Level 2 benchmarks enforced via Infrastructure-as-Code (Terraform) and automated configuration drift detection; unauthorized ports, protocols, and services disabled by default.
- **System & Communications Protection (`SC-7`, `SC-8`, `SC-12`, `SC-13`):** Zero Trust micro-segmentation using Azure Firewalls, Palo Alto NGFWs, and Network Security Groups (NSGs); FIPS 140-3 validated cryptographic modules for data in transit (TLS 1.3) and data at rest (AES-256).
- **Incident Response & System Integrity (`IR-4`, `IR-6`, `SI-4`, `SI-7`):** 24×7 Security Operations Center (SOC) monitoring via Microsoft Defender for Cloud, automated EDR containment, and cryptographic code-signing verification across CI/CD deployment pipelines.
