# DO-POL-010 Cloud Security Policy

**Desert Oil** · Version 1.0 · Classification: Internal

## Document control

| Field | Detail |
| --- | --- |
| Document ID | DO-POL-010 |
| Title | Cloud Security Policy |
| Version | 1.0 |
| Classification | Internal |
| Author | Cloud Security Engineer |
| Owner | IT Manager |
| Reviewer | Information Security Manager |
| Approver | Chief Information Security Officer (CISO) |
| Effective date | 16 November 2026 |
| Current review date | 16 November 2026 |
| Next review date | 16 November 2027 |
| ISO 27002:2022 domain | 5 Organizational controls |
| ISO 27002:2022 sub-domain | Supplier relationships security |
| ISO 27002:2022 controls | 5.23 Information security for use of cloud services (primary); 8.9 Configuration management; 8.15 Logging |
| Regulatory mapping | NCA ECC-2:2024 subdomain 4-2 Cloud Computing and Hosting Cybersecurity; NCA Cloud Cybersecurity Controls (CCC-2:2024) |

**Version history**

| Version | Date | Change | By |
| --- | --- | --- | --- |
| 0.1 | 10 November 2026 | First draft | Cloud Security Engineer |
| 1.0 | 16 November 2026 | Approved for release | CISO |

## 1. Purpose

This policy sets how Desert Oil chooses, configures, monitors and leaves cloud services, and makes clear which security duties belong to Desert Oil and which to the cloud provider.

## 2. Scope

This policy covers all cloud services used for Desert Oil work: Microsoft Azure subscriptions, Microsoft 365, and any software-as-a-service tool that stores or processes Desert Oil information. It applies to everyone who buys, builds on or administers these services.

## 3. Policy statements

**3.1 Approving cloud services**

1. Only cloud services listed in the cloud service register may hold Desert Oil information.
2. A new cloud service must have a security assessment by the Cloud Security Engineer and approval from the CISO before use. Suppliers of cloud services also follow DO-POL-009.
3. For each service, the register must record the shared responsibility split: what the provider secures and what Desert Oil secures.
4. The Cloud Security Engineer must obtain assurance from each provider, such as an ISO 27001 certificate or a SOC 2 report, before use and every 12 months.
5. The register must record how each provider reports security incidents to Desert Oil. Cloud incidents are handled under DO-POL-006.

**3.2 Data in the cloud**

1. The Cloud Security Engineer must store data only in cloud regions the CISO has approved for its classification level under NDMO and NCA rules.
2. The Cloud Security Engineer must encrypt data in storage and in transfer.
3. The contract must give Desert Oil its data back in a usable format and require the provider to delete it when the service ends, as NCA ECC 4-2 requires.
4. Each Tier 1 cloud service must have a written exit plan stating how Desert Oil would move or stop the service.

**3.3 Secure configuration**

1. The Cloud Security Engineer must enforce the Desert Oil Azure baseline on all Azure resources through Azure Policy.
2. The Cloud Security Engineer must deny public network access to storage, databases and management ports unless the CISO approves an exception.
3. Administrator access must use Entra ID with PIM, as DO-POL-004 sets out.

**3.4 Monitoring**

1. The Cloud Security Engineer must enable Microsoft Defender for Cloud on all subscriptions.
2. The SOC Manager must send activity and security logs to Microsoft Sentinel and keep them for at least 12 months.
3. System owners must fix high-severity Defender for Cloud findings within 30 days, unless the CISO accepts one as an exception.

## 4. Roles and responsibilities

| Role | Responsibility |
| --- | --- |
| IT Manager | Owns this policy and the cloud service register |
| Cloud Security Engineer | Assesses new services; maintains the Azure baseline; reviews Defender for Cloud |
| CISO | Approves new services, regions and exceptions |
| SOC Manager | Monitors cloud alerts in Sentinel |
| IAM Specialist | Runs cloud access reviews |

## 5. Compliance monitoring

| Activity | Frequency | Reviewer | Implementer |
| --- | --- | --- | --- |
| Review of this policy | Every 12 months (November) | Information Security Manager | IT Manager |
| Defender for Cloud posture review and high finding tracking | Every month | Information Security Manager | Cloud Security Engineer |
| Cloud access review (Azure roles and subscription owners) | Every 3 months (Mar, Jun, Sep, Dec) | Information Security Manager | IAM Specialist |
| Cloud service register and provider assurance review | Every 12 months (September) | CISO | IT Manager |

## 6. Exceptions

Anyone who needs an exception must raise it in ServiceNow under DO-POL-001 section 6. The CISO decides, and an approved exception lasts at most 6 months.

## 7. Enforcement

Using an unapproved cloud service for Desert Oil information, or turning off a required control, leads to HR disciplinary action for employees, or action under the contract for contractors and vendors. The Cloud Security Engineer may shut the resource down at once.

## 8. Related documents

DO-POL-001 Information Security Policy; DO-POL-002 Information Classification Policy; DO-POL-004 Privileged Account Policy; DO-POL-009 Supplier Security Policy.
