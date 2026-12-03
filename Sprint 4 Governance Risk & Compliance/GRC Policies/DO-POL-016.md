# DO-POL-016 Disaster Recovery Policy

**Desert Oil** · Version 1.0 · Classification: Internal

## Document control

| Field | Detail |
| --- | --- |
| Document ID | DO-POL-016 |
| Title | Disaster Recovery Policy |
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
| ISO 27002:2022 sub-domain | Continuity |
| ISO 27002:2022 controls | 5.30 ICT readiness for business continuity (primary); 8.14 Redundancy of information processing facilities; 8.13 Information backup; 5.29 Information security during disruption |
| Regulatory mapping | NCA ECC-2:2024 subdomain 3-1 (control 3-1-3-3, disaster recovery plans) and subdomain 2-9 (control 2-9-3-2, quick recovery after cybersecurity incidents) |

**Version history**

| Version | Date | Change | By |
| --- | --- | --- | --- |
| 0.1 | 10 November 2026 | First draft | Cloud Security Engineer |
| 1.0 | 16 November 2026 | Approved for release | CISO |

## 1. Purpose

This policy sets how Desert Oil declares a disaster, recovers its IT, OT and cloud services in a fixed order, and returns to normal operation. DO-POL-015 sets the recovery targets and DO-POL-013 provides the backups; this policy covers the recovery itself.

## 2. Scope

This policy covers every Tier 1 and Tier 2 service in the backup register (DO-POL-013), the standby data centre and Azure recovery region, and the OT systems at plants, terminals and pipeline sites.

## 3. Policy statements

**3.1 Declaring a disaster.** A disaster is any of: a Tier 1 service down for more than 12 hours (half of its 24-hour recovery time objective); loss of a data centre or main site; or a destructive cyber attack, such as a wiper or ransomware, affecting many systems at once. The IT Manager must recommend a declaration to the Crisis Management Team, and the CEO as its chair decides. The IT Manager must record the time of the declaration in ServiceNow, or in the offline log if ServiceNow is down.

**3.2 Disaster recovery plans**

1. The IT Manager must keep a disaster recovery plan for each Tier 1 service, listing its recovery steps, the systems it depends on, its recovery targets from DO-POL-015, the capacity the standby must provide, and named contacts. The ISSC must approve the plans each year together with the continuity plans in DO-POL-015.
2. The IT Manager must keep a printed and an encrypted offline copy of all plans at Dhahran headquarters and at the Ras Tanura control building, so the plans can be used when the network is down.

**3.3 Recovery order.** The IT Manager must recover services in this order, unless the Crisis Management Team decides otherwise:

| Order | Services | Reason |
| --- | --- | --- |
| 1 | Safety systems and OT operations | People and plant first; OT keeps running isolated from IT where possible |
| 2 | Security and identity: firewalls, Entra ID, Sentinel | Needed to rebuild every other service safely |
| 3 | Communications: email, phones | Coordinate staff, suppliers and regulators |
| 4 | Business Tier 1: ERP, export scheduling | Restore payments and crude shipments |
| 5 | Tier 2, then Tier 3 | Remaining services |

**3.4 Standby site**

1. Each Tier 1 service must have a standby in the second data centre or the Azure recovery region, as DO-POL-015 requires.
2. The standby must carry the same security controls as the main site, including MFA, logging to Sentinel and the same firewall rules.
3. Each plan must state whether failover to the standby is automatic or manual, and who triggers a manual failover.
4. Sentinel must alert the SOC when replication to the standby fails or falls behind the recovery point objective.

**3.5 Recovery after a cyber attack**

1. The Incident Response Lead must preserve evidence before systems are wiped or rebuilt, under DO-POL-006.
2. The IT Manager must rebuild systems from known-good images, not repair them in place, and restore data only from the last backup confirmed free of malware.
3. The IAM Specialist must reset all privileged credentials, including break-glass accounts, before rebuilt systems go live.
4. The Incident Response Lead must confirm each rebuilt system is clean before it reconnects to the network.

**3.6 Return to normal.** The Crisis Management Team decides when to fail back to the main site. The IT Manager must copy back and check data changed at the standby before failback. The IT Manager must hold a post-disaster review within 10 working days and update the plans with what was learned.

**3.7 Testing**

1. The full disaster recovery test of Tier 1 systems runs every 12 months, as DO-POL-013 requires, and must include a failover to the standby site.
2. Each plan owner must walk through their plan with their team every 12 months to check steps and contacts are current.

## 4. Roles and responsibilities

| Role | Responsibility |
| --- | --- |
| IT Manager | Owns this policy and the plans; recommends declarations; leads ICT recovery |
| CEO and Crisis Management Team | Declare a disaster; set recovery priorities; decide failback |
| Cloud Security Engineer | Runs Azure failover and the standby region |
| Head of OT Operations and OT Security Engineer | Lead OT recovery and safety decisions |
| Incident Response Lead | Preserves evidence; confirms rebuilt systems are clean |
| IAM Specialist | Resets credentials before systems go live |
| CISO | Approves security decisions during recovery |

## 5. Compliance monitoring

| Activity | Frequency | Reviewer | Implementer |
| --- | --- | --- | --- |
| Review of this policy | Every 12 months (November) | Information Security Manager | IT Manager |
| Disaster recovery plan walk-through and update | Every 12 months (August) | CISO | IT Manager |
| Standby site readiness check (replication health, security settings match) and offline plan copies check | Every 3 months (Mar, Jun, Sep, Dec) | Information Security Manager | Cloud Security Engineer |

The yearly full disaster recovery test is tracked under DO-POL-013 to avoid a duplicate entry.

## 6. Exceptions

Anyone who needs an exception must raise it in ServiceNow under DO-POL-001 section 6. The CISO decides, and an approved exception lasts at most 6 months. The IT Manager must list any Tier 1 service without a working standby in the security risk register.

## 7. Enforcement

Failing to maintain a disaster recovery plan, or reconnecting a system after an attack without clearance, leads to HR disciplinary action for employees, or action under the contract for contractors and vendors.

## 8. Related documents

DO-POL-006 Incident Management Policy; DO-POL-008 OT/ICS Security Policy; DO-POL-013 Backup and Recovery Policy; DO-POL-015 Business Continuity (ICT Readiness) Policy.
