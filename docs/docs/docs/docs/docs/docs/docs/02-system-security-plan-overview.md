# System Security Plan (SSP) Overview — Blue Ridge Medical Telehealth System (BRM-TS)

## 1. System Identification & Purpose
- **System Name:** Blue Ridge Medical Telehealth System (BRM-TS)
- **System Identifier:** `brmprod` (Microsoft Azure Gov Subscription)
- **System Owner:** BRM Clinical Operations
- **Categorization (FIPS 199):** **High** impact across Confidentiality, Integrity, and Availability due to processing Protected Health Information (PHI), behavioral health records (**42 CFR Part 2**), and Personally Identifiable Information (PII) to support critical, life-safety rural healthcare delivery
- **Purpose:** Hybrid-cloud telehealth platform bridging rural healthcare gaps by integrating on-premises medical carts and infrastructure with cloud-hosted microservices for secure patient consultation[cite: 3]

## 2. System Boundary, Environment & Data Flows
- **Authorization Boundary:** Encompasses the on-premises VMware infrastructure and the `brmprod` Microsoft Azure Gov subscription[cite: 3]
- **Major System Components:** Palo Alto PA3220 firewalls, F5 BIG-IP load balancer, Cisco ISE Network Access Control (NAC), Azure Kubernetes Service (AKS) microservices, and Transparent Data Encryption (TDE)-enabled Azure SQL[cite: 3]
- **Environment & Architecture:** Hybrid-cloud security posture grounded in Zero Trust principles, using VLAN segmentation (VLANs 10–60) enforced by Cisco ISE on-premises and mutual TLS (mTLS) for service-to-service traffic in AKS[cite: 3]
- **Data Flows & Interconnections:**
  - **Patient Ingress:** HTTPS (TLS 1.2+) GraphQL calls[cite: 3]
  - **Internal Transit:** mTLS-secured communication using SPIFFE IDs within the AKS cluster[cite: 3]
  - **External Integration:** FHIR R4/HTTPS for Electronic Health Record (EHR) exchanges and SOAP/HTTPS for legacy billing adapters[cite: 3]

## 3. Control Implementation Matrix (NIST SP 800-53 Rev. 5 High Baseline)
| Control ID | Status | Responsibility | Implementation Summary |
| :--- | :--- | :--- | :--- |
| `AC-2` | Implemented | Organizational | Account lifecycle managed via Azure AD with automated scripts enforcing account disablement within 24 hours[cite: 4] |
| `AC-3` | Implemented | Organizational | Access enforced via Role-Based Access Control (RBAC) and GraphQL query authorization[cite: 4] |
| `AU-2` | Implemented | Organizational | Audit logs captured in Splunk indexers via Azure Monitor integration[cite: 4] |
| `AU-6` | Implemented | Organizational | Weekly manual audit log review conducted by the Information System Security Officer (ISSO)[cite: 4] |
| `CM-6` | Implemented | Hybrid | Azure Policy enforces configuration baselines, and AKS Infrastructure-as-Code (IaC) templates help prevent drift[cite: 4] |
| `CM-7` | Implemented | Organizational | Least functionality enforced by stripping unnecessary components from container images[cite: 4] |
| `IA-2` | Implemented | Inherited (Azure) | Multi-factor authentication (MFA) enforced at the Azure tenant level for all access[cite: 4] |
| `IR-4` | Implemented | Organizational | Incident handling procedures managed by the internal Security Operations Center (SOC)[cite: 4] |
| `IR-6` | Implemented | Organizational | Automated incident reporting triggers configured via Microsoft Sentinel[cite: 4] |
| `SC-7` | Implemented | Hybrid | Cisco ISE enforces on-premises network segmentation while Azure Network Security Groups (NSGs) protect the cloud perimeter[cite: 4] |
| `SC-8` | Implemented | Organizational | mTLS/TLS 1.3 enforced for internal service-to-service transit (using SPIFFE IDs in AKS) and TLS 1.2+ for external patient ingress[cite: 3, 4] |
| `SC-12` | Implemented | Inherited (Azure) | Cryptographic keys managed through Azure Key Vault[cite: 4] |
| `SC-13` | Implemented | Organizational | Approved cryptographic modules applied for data protection[cite: 4] |
| `SI-4` | Implemented | Organizational | Real-time monitoring of AKS workloads via Microsoft Defender for Cloud[cite: 4] |
| `SI-7` | Implemented | Organizational | Integrity verification performed through CI/CD pipeline signing[cite: 4] |

> **Governance & AI Drafting Note:** Control narratives are maintained under ISSO and stakeholder review; where AI-assisted drafting is used for control statements (such as `SC-8`), narratives are reviewed and refined for technical accuracy and alignment with system documentation standards[cite: 2, 4].
