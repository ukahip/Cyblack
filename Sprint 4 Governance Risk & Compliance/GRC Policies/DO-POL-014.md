# DO-POL-014 Vulnerability and Patch Management Policy

**Desert Oil** · Version 1.0 · Classification: Internal

## Document control

| Field | Detail |
| --- | --- |
| Document ID | DO-POL-014 |
| Title | Vulnerability and Patch Management Policy |
| Version | 1.0 |
| Classification | Internal |
| Author | Vulnerability Management Analyst |
| Owner | IT Manager |
| Reviewer | Information Security Manager |
| Approver | Chief Information Security Officer (CISO) |
| Effective date | 16 November 2026 |
| Current review date | 16 November 2026 |
| Next review date | 16 November 2027 |
| ISO 27002:2022 domain | 8 Technological controls |
| ISO 27002:2022 sub-domain | Threat and vulnerability management |
| ISO 27002:2022 controls | 8.8 Management of technical vulnerabilities (primary); 8.32 Change management; 5.9 Inventory of information and other associated assets |
| Regulatory mapping | NCA ECC-2:2024 subdomains 2-10 Vulnerabilities Management and 2-11 Penetration Testing |

**Version history**

| Version | Date | Change | By |
| --- | --- | --- | --- |
| 0.1 | 10 November 2026 | First draft | Vulnerability Management Analyst |
| 1.0 | 16 November 2026 | Approved for release | CISO |

## 1. Purpose

This policy sets how Desert Oil finds, ranks and fixes security weaknesses in its systems before attackers use them. Groups active against Saudi organisations, such as DragonForce, break in through known flaws like CVE-2025-5777 (CitrixBleed 2).

## 2. Scope

This policy covers all Desert Oil servers, endpoints, network devices, applications, cloud services and OT systems, including systems run for Desert Oil by suppliers.

## 3. Policy statements

**3.1 Asset inventory.** The IT Manager must keep an inventory of all hardware and software, with vendor, product, version, location and owner. A system not in the inventory must not connect to the Desert Oil network.

**3.2 Finding vulnerabilities**

1. The Vulnerability Management Analyst must run authenticated vulnerability scans of all IT servers and endpoints every month, and of internet-facing systems every week.
2. Defender for Cloud must assess Azure resources continuously, under DO-POL-010.
3. The analyst must not actively scan live OT systems. The OT Security Engineer finds OT vulnerabilities through passive monitoring, vendor advisories and the OT asset inventory, as DO-POL-008 sets out.
4. An approved external tester must run a penetration test of internet-facing systems every 12 months, and after any major change to them.
5. The analyst must subscribe to vendor security advisories, NCA alerts and the CISA Known Exploited Vulnerabilities list.
6. The software owner must check the third-party libraries in software built by or for Desert Oil for known vulnerabilities before each release.

**3.3 Ranking and fix times.** The analyst must rate each vulnerability by its CVSS score, raised one level if it is being exploited in the wild or the system faces the internet. System owners must apply fixes within:

| Severity | Fix within |
| --- | --- |
| Critical | 7 days if internet-facing or actively exploited; 14 days otherwise |
| High | 30 days |
| Medium | 90 days |
| Low | 180 days, or the next planned upgrade |

**3.4 Patching**

1. System owners must install patches only from the vendor or another approved source, after checking their authenticity.
2. System owners must test patches in a non-production environment and put them live through change management, as NCA ECC 2-10-3-4 requires. An urgent fix for an active attack follows DO-POL-006.
3. The IT Manager must set endpoints and browsers to take vendor updates automatically, and record the reason for any device left out.
4. The analyst must rescan to confirm each fix worked.
5. The analyst must record every step, from finding to fix or accepted risk, in ServiceNow so auditors can trace the history.

**3.5 When a fix is not possible.** If no patch exists or a system cannot be patched, which is common in OT, the system owner must apply a compensating control within the same deadline: a vendor workaround, switching off the affected service, a firewall rule, virtual patching or extra monitoring. The CISO must approve the risk, and the Information Security Manager must record it in the security risk register.

**3.6 Reports from outside.** The Information Security Manager must publish a security contact address on the Desert Oil website so researchers and suppliers can report vulnerabilities. Supplier contracts must require suppliers to report vulnerabilities in what they deliver, under DO-POL-009.

## 4. Roles and responsibilities

| Role | Responsibility |
| --- | --- |
| IT Manager | Owns this policy and the asset inventory; makes sure patches are applied on time |
| Vulnerability Management Analyst | Runs scans; ranks findings; tracks fixes; rescans |
| System owners | Fix or apply compensating controls by the deadline |
| OT Security Engineer | Assesses and treats OT vulnerabilities with the Head of OT Operations |
| CISO | Approves accepted risks and exceptions |

## 5. Compliance monitoring

| Activity | Frequency | Reviewer | Implementer |
| --- | --- | --- | --- |
| Review of this policy | Every 12 months (November) | Information Security Manager | IT Manager |
| Scan results and overdue fix report | Every month | Information Security Manager | Vulnerability Management Analyst |
| Patch compliance report to the ISSC | Every 3 months (Mar, Jun, Sep, Dec) | CISO | IT Manager |
| External penetration test of internet-facing systems | Every 12 months (May) | CISO | Vulnerability Management Analyst |
| OT vulnerability and compensating control review | Every 6 months (Jun, Dec) | Head of OT Operations | OT Security Engineer |

## 6. Exceptions

Anyone who needs an exception must raise it in ServiceNow under DO-POL-001 section 6. The CISO decides, and an approved exception lasts at most 6 months, with a compensating control in place.

## 7. Enforcement

Refusing or delaying an approved patch past its deadline without an exception leads to HR disciplinary action for employees, or action under the contract for contractors and vendors.

## 8. Related documents

DO-POL-001 Information Security Policy; DO-POL-006 Incident Management Policy; DO-POL-008 OT/ICS Security Policy; DO-POL-009 Supplier Security Policy; DO-POL-010 Cloud Security Policy.
