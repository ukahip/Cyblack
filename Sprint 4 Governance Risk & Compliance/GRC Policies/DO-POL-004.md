# DO-POL-004 Privileged Account Policy

**Desert Oil** · Version 1.0 · Classification: Internal

## Document control

| Field | Detail |
| --- | --- |
| Document ID | DO-POL-004 |
| Title | Privileged Account Policy |
| Version | 1.0 |
| Classification | Internal |
| Author | IAM Specialist |
| Owner | Information Security Manager |
| Reviewer | GRC Analyst |
| Approver | Chief Information Security Officer (CISO) |
| Effective date | 16 November 2026 |
| Current review date | 16 November 2026 |
| Next review date | 16 November 2027 |
| ISO 27002:2022 domain | 8 Technological controls |
| ISO 27002:2022 sub-domain | Identity and access management |
| ISO 27002:2022 controls | 8.2 Privileged access rights (primary); 5.18 Access rights; 8.5 Secure authentication; 8.15 Logging |
| Regulatory mapping | NCA ECC-2:2024 subdomain 2-2 Identity and Access Management |

**Version history**

| Version | Date | Change | By |
| --- | --- | --- | --- |
| 0.1 | 10 November 2026 | First draft | IAM Specialist |
| 1.0 | 16 November 2026 | Approved for release | CISO |

## 1. Purpose

This policy sets the rules for administrator and other privileged access at Desert Oil, so that only approved, named people hold those rights, and only for as long as they need them. Attackers who reach these accounts can wipe systems, as Shamoon did, so they carry stricter controls than ordinary accounts.

## 2. Scope

This policy covers every account that can change system settings, security controls, other accounts or data it does not own: domain and Entra ID administrators, Azure subscription owners, server, database and network administrators, OT engineering workstation accounts, break-glass accounts and privileged service accounts. It applies to employees, contractors and vendor staff.

## 3. Policy statements

**3.1 Separate accounts**

1. Each privileged user must have a separate administrator account, named with the prefix adm-, used only for administration.
2. Administrator accounts must not be used for email, web browsing or day-to-day work.
3. Shared administrator accounts are not allowed, except the break-glass accounts in 3.4.
4. System administrators must disable or rename built-in generic administrator accounts, such as Administrator or root, where the system allows, and keep their passwords in the password vault.

**3.2 Granting privileged access**

1. Privileged access must be requested in ServiceNow and approved by the system owner and the Information Security Manager.
2. The IAM Specialist must set privileged roles in Entra ID and Azure as eligible-only in Privileged Identity Management (PIM), so users activate them just in time for at most 8 hours.
3. Global Administrator activation also needs approval from a second Global Administrator.
4. Privileged access to OT systems must go through the OT jump host set out in DO-POL-008.
5. The IAM Specialist must grant privileged access only to people trained to administer that system.

**3.3 Authentication and logging**

1. Every privileged account must use phishing-resistant MFA, such as a FIDO2 security key.
2. The SOC Manager must log all privileged sign-ins, role activations and changes to Microsoft Sentinel and keep them for at least 12 months.

**3.4 Break-glass accounts**

1. Desert Oil keeps two cloud-only break-glass accounts for use when normal sign-in fails.
2. The CISO must keep their credentials split and sealed in the CISO's safe. Any sign-in must raise an alert to the SOC.
3. The IAM Specialist must test both accounts every 6 months and record the test in ServiceNow.

**3.5 Review and removal**

1. The IAM Specialist must review all privileged accounts and role assignments every 3 months. The IAM Specialist must remove access no longer needed within 5 working days of the review.
2. The IAM Specialist must disable leavers' privileged accounts within 24 hours of the HR leaving date.
3. The IAM Specialist must also review privileged access after any reorganisation or change of role, not only at the quarterly review.

## 4. Roles and responsibilities

| Role | Responsibility |
| --- | --- |
| Information Security Manager | Owns this policy; approves privileged access; reviews evidence |
| IAM Specialist | Manages PIM, runs reviews and break-glass tests |
| SOC Manager | Monitors privileged activity in Sentinel and responds to alerts |
| System owners | Approve and confirm the privileged access their systems need |
| Privileged users | Use administrator accounts only for administration |

## 5. Compliance monitoring

| Activity | Frequency | Reviewer | Implementer |
| --- | --- | --- | --- |
| Review of this policy | Every 12 months (November) | GRC Analyst | Information Security Manager |
| Review of privileged accounts | Every 3 months (Mar, Jun, Sep, Dec) | Information Security Manager | IAM Specialist |
| Privileged activity report from Sentinel | Every month | Information Security Manager | SOC Manager |
| Break-glass account test | Every 6 months (Apr, Oct) | Information Security Manager | IAM Specialist |
| Sentinel log retention check (privileged and cloud logs kept at least 12 months) | Every 12 months (August) | Information Security Manager | SOC Manager |

## 6. Exceptions

Anyone who needs an exception must raise it in ServiceNow under DO-POL-001 section 6. The CISO decides, and an approved exception lasts at most 6 months. A legacy or OT system that cannot support MFA must have a compensating control, such as access only through the MFA-protected jump host.

## 7. Enforcement

Misuse of privileged access leads to HR disciplinary action for employees, or action under the contract for contractors and vendors. The IAM Specialist removes the access at once.

## 8. Related documents

DO-POL-001 Information Security Policy; DO-POL-003 Identity Management and Access Control Policy; DO-POL-006 Incident Management Policy; DO-POL-008 OT/ICS Security Policy; DO-POL-010 Cloud Security Policy.
