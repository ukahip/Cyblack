# DO-POL-012 Threat Intelligence Policy

**Desert Oil** · Version 1.0 · Classification: Internal

## Document control

| Field | Detail |
| --- | --- |
| Document ID | DO-POL-012 |
| Title | Threat Intelligence Policy |
| Version | 1.0 |
| Classification | Internal |
| Author | Threat Intelligence Analyst |
| Owner | SOC Manager |
| Reviewer | Information Security Manager |
| Approver | Chief Information Security Officer (CISO) |
| Effective date | 16 November 2026 |
| Current review date | 16 November 2026 |
| Next review date | 16 November 2027 |
| ISO 27002:2022 domain | 5 Organizational controls |
| ISO 27002:2022 sub-domain | Threat and vulnerability management |
| ISO 27002:2022 controls | 5.7 Threat intelligence (primary); 5.24 Information security incident management planning and preparation; 8.16 Monitoring activities |
| Regulatory mapping | NCA ECC-2:2024 subdomain 2-13 Cybersecurity Incident and Threat Management (2-13-3-4 sharing with the NCA; 2-13-3-5 threat intelligence feeds) |

**Version history**

| Version | Date | Change | By |
| --- | --- | --- | --- |
| 0.1 | 10 November 2026 | First draft | Threat Intelligence Analyst |
| 1.0 | 16 November 2026 | Approved for release | CISO |

## 1. Purpose

This policy sets how Desert Oil collects, analyses, uses and shares information about threats, so that defences and decisions are based on the attackers that actually target Saudi oil and gas, such as OilRig, MuddyWater and DragonForce.

## 2. Scope

This policy covers all threat intelligence work at Desert Oil, the sources it uses and the people who receive it, across IT, OT and cloud.

## 3. Policy statements

**3.1 Intelligence requirements.** The CISO must approve Desert Oil's priority intelligence requirements every January. They must cover at least: groups targeting oil and gas, groups targeting Saudi Arabia, threats to OT and industrial control systems, and abuse of Desert Oil's name and domains.

**3.2 Sources.** The Threat Intelligence Analyst must keep a register of approved sources, vetted for reliability, and review it every 12 months. Approved sources include NCA alerts, the OpenCTI platform with the AlienVault OTX feed, security vendor reports and Desert Oil's own incident data. Before use, the analyst must check collected information against a second source or give it a confidence rating, and remove duplicates.

**3.3 Three levels of intelligence.** The Threat Intelligence Analyst must produce:

| Level | Content | Audience and timing |
| --- | --- | --- |
| Strategic | Who is targeting Desert Oil and why; trends in the threat landscape | ISSC, every 3 months |
| Tactical | Attacker methods, tools and techniques, mapped to MITRE ATT&CK | SOC, IT and OT engineers, every month |
| Operational | Indicators of compromise (IPs, domains, file hashes) for active campaigns | SOC, within 24 hours of validation |

**3.4 Using intelligence**

1. The Threat Intelligence Analyst must add validated high-confidence indicators to Sentinel and Defender detection or block lists within 24 hours.
2. The Information Security Manager must add new threats that raise Desert Oil's risk to the security risk register in ServiceNow.
3. Tactical intelligence must feed the scenarios for incident response tabletop exercises under DO-POL-006.
4. Tactical intelligence must also shape the scope of penetration tests, so tests copy the methods of groups that target Desert Oil.

**3.5 Sharing.** The SOC Manager must share incident notifications, indicators and threat information with the NCA as NCA ECC 2-13 requires, and may share with trusted industry peers once the CISO approves. Staff must label all shared and received intelligence with a Traffic Light Protocol (TLP) level and handle it to that level.

## 4. Roles and responsibilities

| Role | Responsibility |
| --- | --- |
| SOC Manager | Owns this policy; makes sure intelligence reaches detection rules |
| Threat Intelligence Analyst | Collects, analyses and reports intelligence; manages sources |
| CISO | Approves intelligence requirements; approves sharing outside Desert Oil |
| Information Security Manager | Adds intelligence-driven risks to the risk register |

## 5. Compliance monitoring

| Activity | Frequency | Reviewer | Implementer |
| --- | --- | --- | --- |
| Review of this policy | Every 12 months (November) | Information Security Manager | SOC Manager |
| Priority intelligence requirements approved | Every 12 months (January) | CISO | Threat Intelligence Analyst |
| Source register review | Every 12 months (January) | SOC Manager | Threat Intelligence Analyst |
| Tactical threat brief to SOC and engineers, with indicator upload times | Every month | SOC Manager | Threat Intelligence Analyst |
| Strategic threat report to the ISSC | Every 3 months (Mar, Jun, Sep, Dec) | CISO | Threat Intelligence Analyst |

## 6. Exceptions

Anyone who needs an exception must raise it in ServiceNow under DO-POL-001 section 6. The CISO decides, and an approved exception lasts at most 6 months.

## 7. Enforcement

Sharing intelligence against its TLP label, or outside Desert Oil without CISO approval, leads to HR disciplinary action for employees, or action under the contract for contractors and vendors.

## 8. Related documents

DO-POL-001 Information Security Policy; DO-POL-006 Incident Management Policy; DO-POL-008 OT/ICS Security Policy; DO-POL-011 Security Awareness and Training Policy.
