# DO-POL-003 Identity Management and Access Control Policy

**Desert Oil** · Version 1.0 · Classification: Internal

## Document control

| Field | Detail |
| --- | --- |
| Document ID | DO-POL-003 |
| Title | Identity Management and Access Control Policy |
| Version | 1.0 |
| Classification | Internal |
| Author | IAM Specialist |
| Owner | Information Security Manager |
| Reviewer | GRC Analyst |
| Approver | Chief Information Security Officer (CISO) |
| Effective date | 16 November 2026 |
| Current review date | 16 November 2026 |
| Next review date | 16 November 2027 |
| ISO 27002:2022 domain | 5 Organizational controls |
| ISO 27002:2022 sub-domain | Identity and access management |
| ISO 27002:2022 controls | 5.15 Access control (primary); 5.16 Identity management; 5.17 Authentication information; 5.18 Access rights; 8.5 Secure authentication |
| Regulatory mapping | NCA ECC-2:2024 subdomain 2-2 Identity and Access Management |

**Version history**

| Version | Date | Change | By |
| --- | --- | --- | --- |
| 0.1 | 10 November 2026 | First draft | IAM Specialist |
| 1.0 | 16 November 2026 | Approved for release | CISO |

## 1. Purpose

This policy sets the rules for creating identities and for granting, changing, reviewing and removing access to Desert Oil systems and information, so that only authorised people and services can reach them and every action traces back to one named identity.

## 2. Scope

This policy applies to every identity that can sign in to a Desert Oil system: employees, contractors, vendor staff and service accounts, across corporate IT, OT and cloud. Administrator access is also covered by DO-POL-004.

## 3. Policy statements

**3.1 Identities**

1. Each person must have one unique identity in Entra ID. Shared user accounts are not allowed.
2. A service account must have a named owner, be listed in the identity register, and must not be used for interactive sign-in.
3. Contractor and vendor accounts must carry an end date no later than the contract end, and at most 6 months ahead. The sponsor must renew them before they expire.
4. The IAM Specialist must keep records of identity creation, change, removal and sign-in for at least 12 months in Entra ID logs and ServiceNow.

**3.2 Granting access**

1. Access must be requested in ServiceNow and approved by the line manager and the system owner before the IAM Specialist grants it.
2. The IAM Specialist must grant access by role, on least privilege and need to know. Access to Secret or Top Secret information needs the information owner's approval as well.

**3.3 Movers and leavers**

1. When a person changes role, the IAM Specialist must remove access the new role does not need within 5 working days of the HR change notice.
2. When a person leaves, the IAM Specialist must disable their accounts within 24 hours of the HR leaving date. HR must send the leaving notice at least 5 working days ahead, or on the same day for a dismissal.
3. The IAM Specialist must configure Entra ID to disable accounts with no sign-in for 90 days.
4. Site security must change or cancel physical access badges at the same time as the IAM Specialist changes system access.

**3.4 Authentication**

1. The IAM Specialist must enforce multi-factor authentication (MFA) for email, remote access, cloud services and every OT remote session.
2. Passwords must be at least 14 characters. Passwords do not expire on a schedule; users must change a password at once when compromise is suspected.
3. Users must not share passwords or MFA devices, and must never write passwords on paper or store them in plain text files.
4. The IT service desk must make temporary passwords unique, send them over a protected channel (never plain email) and force a change at first sign-in.
5. The IT service desk must verify a person's identity, by a call-back to their registered phone or in person, before resetting a password or MFA device.
6. System owners must change default vendor passwords on any system or device, including OT devices, before it goes live.
7. Staff must not reuse their Desert Oil password on any other service.

**3.5 Access reviews.** System owners must review user access to their systems every 3 months, with the IAM Specialist removing access marked as not needed within 5 working days.

## 4. Roles and responsibilities

| Role | Responsibility |
| --- | --- |
| Information Security Manager | Owns this policy; checks review evidence |
| IAM Specialist | Creates, changes and disables identities; runs access reviews |
| System owners | Approve access requests; complete reviews every 3 months |
| HR Manager | Sends joiner, mover and leaver notices on time |
| Line managers and sponsors | Approve access for their staff, contractors and vendors |

## 5. Compliance monitoring

| Activity | Frequency | Reviewer | Implementer |
| --- | --- | --- | --- |
| Review of this policy | Every 12 months (November) | GRC Analyst | Information Security Manager |
| User access review by system owners | Every 3 months (Mar, Jun, Sep, Dec) | Information Security Manager | IAM Specialist |
| Mover and leaver check: HR change list against account changes (24-hour leaver and 5-day mover rules) | Every month | Information Security Manager | IAM Specialist |
| Inactive account report (90 days) | Every month | Information Security Manager | IAM Specialist |
| Service account and contractor account review | Every 3 months (Mar, Jun, Sep, Dec) | Information Security Manager | IAM Specialist |

## 6. Exceptions

Anyone who needs an exception must raise it in ServiceNow under DO-POL-001 section 6. The CISO decides, and an approved exception lasts at most 6 months.

## 7. Enforcement

Sharing an account or password, or using access without approval, leads to HR disciplinary action for employees, or action under the contract for contractors and vendors. The IAM Specialist may disable such accounts at once.

## 8. Related documents

DO-POL-001 Information Security Policy; DO-POL-004 Privileged Account Policy; DO-POL-008 OT/ICS Security Policy; DO-POL-009 Supplier Security Policy.
