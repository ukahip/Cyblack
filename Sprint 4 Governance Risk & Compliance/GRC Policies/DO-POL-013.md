# DO-POL-013 Backup and Recovery Policy

**Desert Oil** · Version 1.0 · Classification: Internal

## Document control

| Field | Detail |
| --- | --- |
| Document ID | DO-POL-013 |
| Title | Backup and Recovery Policy |
| Version | 1.0 |
| Classification | Internal |
| Author | Cloud Security Engineer |
| Owner | IT Manager |
| Reviewer | Information Security Manager |
| Approver | Chief Information Security Officer (CISO) |
| Effective date | 16 November 2026 |
| Current review date | 16 November 2026 |
| Next review date | 16 November 2027 |
| ISO 27002:2022 domain | 8 Technological controls |
| ISO 27002:2022 sub-domain | Continuity |
| ISO 27002:2022 controls | 8.13 Information backup (primary); 5.30 ICT readiness for business continuity |
| Regulatory mapping | NCA ECC-2:2024 subdomain 2-9 Backup and Recovery Management; subdomain 3-1 (control 3-1-3-3, disaster recovery plans) |

**Version history**

| Version | Date | Change | By |
| --- | --- | --- | --- |
| 0.1 | 10 November 2026 | First draft | Cloud Security Engineer |
| 1.0 | 16 November 2026 | Approved for release | CISO |

## 1. Purpose

This policy sets how Desert Oil backs up and restores its information, systems and OT configurations, so that it can recover from a wiper or ransomware attack, a failure or a disaster within agreed times.

## 2. Scope

This policy covers all Desert Oil systems and data in its data centres, in Azure and Microsoft 365, and OT system configurations and programs at plants and pipeline sites.

## 3. Policy statements

**3.1 Backup tiers.** The IT Manager must assign every system to a tier in the backup register, with its recovery point objective (RPO: how much data may be lost) and recovery time objective (RTO: how long it may be down):

| Tier | Examples | Backup frequency | Kept for | RPO | RTO |
| --- | --- | --- | --- | --- | --- |
| 1 Critical | Identity systems, ERP, email, OT configurations | At least daily | 90 days | 24 hours | 24 hours |
| 2 Important | File shares, department systems | Daily | 60 days | 24 hours | 72 hours |
| 3 Other | Test and training systems | Weekly | 30 days | 7 days | 7 days |

**3.2 Protected copies.** The IT Manager must keep at least three copies of Tier 1 and Tier 2 data, on two different types of storage, with one copy that is immutable or offline so that ransomware or a wiper cannot change or delete it. The IT Manager must hold at least one copy at a second approved location away from the main site.

**3.3 Securing backups**

1. The Cloud Security Engineer must encrypt backups in storage and in transfer.
2. Backup systems must use separate administrator accounts with phishing-resistant MFA, not joined to the main domain, so that a compromised domain cannot reach the backups.
3. The OT Security Engineer must back up OT programs and configurations after every change, as DO-POL-008 requires, and keep the copies offline.
4. The IT Manager must scan backups for malware and check their integrity, so that damaged or infected data is caught before it replaces good copies.
5. The IT Manager must store offline backup media in a locked, fire-protected room with the same physical controls as the main data centre.

**3.4 Monitoring jobs.** IT operations must check backup job results every working day. IT operations must fix and rerun a failed Tier 1 backup within 1 working day.

**3.5 Testing restores**

1. The IT Manager must restore a sample of Tier 1 systems every 3 months to a separate test environment, never over the live system, and record whether the RTO was met.
2. The IT Manager must run a full disaster recovery test of Tier 1 systems every 12 months.
3. The IT Manager must keep a written restore procedure for every Tier 1 system and update it after each test.

## 4. Roles and responsibilities

| Role | Responsibility |
| --- | --- |
| IT Manager | Owns this policy and the backup register; runs restore and recovery tests |
| Cloud Security Engineer | Configures Azure Backup, immutable storage and encryption |
| OT Security Engineer | Takes and stores OT configuration backups |
| IAM Specialist | Reviews backup administrator accounts |
| System owners | Confirm the tier, RPO and RTO for their systems |

## 5. Compliance monitoring

| Activity | Frequency | Reviewer | Implementer |
| --- | --- | --- | --- |
| Review of this policy and the backup register | Every 12 months (November) | Information Security Manager | IT Manager |
| Backup job success report (failed jobs and fix times) | Every month | Information Security Manager | IT Manager |
| Tier 1 sample restore test | Every 3 months (Mar, Jun, Sep, Dec) | Information Security Manager | IT Manager |
| Full disaster recovery test of Tier 1 systems | Every 12 months (September) | CISO | IT Manager |
| Backup administrator account review | Every 3 months (Mar, Jun, Sep, Dec) | Information Security Manager | IAM Specialist |

## 6. Exceptions

Anyone who needs an exception must raise it in ServiceNow under DO-POL-001 section 6. The CISO decides, and an approved exception lasts at most 6 months. The IT Manager must list any system that cannot meet its RTO in the security risk register.

## 7. Enforcement

Disabling or skipping backups of a Tier 1 or Tier 2 system without approval leads to HR disciplinary action for employees, or action under the contract for contractors and vendors.

## 8. Related documents

DO-POL-001 Information Security Policy; DO-POL-006 Incident Management Policy; DO-POL-008 OT/ICS Security Policy; DO-POL-010 Cloud Security Policy.
