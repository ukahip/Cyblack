# DO-POL-015 Business Continuity (ICT Readiness) Policy

Nov 16, 2026 · @Orion

**Desert Oil** · Version 1.0 · Classification: Internal

## Document control

| Field | Detail |
| --- | --- |
| Document ID | DO-POL-015 |
| Title | Business Continuity (ICT Readiness) Policy |
| Version | 1.0 |
| Classification | Internal |
| Author | GRC Analyst |
| Owner | IT Manager |
| Reviewer | Information Security Manager |
| Approver | Chief Information Security Officer (CISO) |
| Effective date | 16 November 2026 |
| Current review date | 16 November 2026 |
| Next review date | 16 November 2027 |
| ISO 27002:2022 domain | 5 Organizational controls |
| ISO 27002:2022 sub-domain | Continuity |
| ISO 27002:2022 controls | 5.30 ICT readiness for business continuity (primary); 5.29 Information security during disruption; 8.14 Redundancy of information processing facilities |
| Regulatory mapping | NCA ECC-2:2024 subdomain 3-1 Cybersecurity Resilience Aspects of Business Continuity Management (3-1-3-1 to 3-1-3-3) |

**Version history**

| Version | Date | Change | By |
| --- | --- | --- | --- |
| 0.1 | 10 November 2026 | First draft | GRC Analyst |
| 1.0 | 16 November 2026 | Approved for release | CISO |

## 1. Purpose

This policy sets how Desert Oil keeps its IT and OT services running, or restores them within agreed times, after a cyber attack, failure or disaster, and how it keeps security in place during recovery. It draws on the 2012 Shamoon attack, which left Saudi Aramco without most of its computers for weeks.

## 2. Scope

This policy covers the IT, OT and cloud services that support Desert Oil's critical business processes at all sites.

## 3. Policy statements

**3.1 Business impact analysis.** The IT Manager must lead a business impact analysis every 12 months with each business head. It must list Desert Oil's critical processes, the ICT services each one needs, and a recovery time objective (RTO) and recovery point objective (RPO) for each service. It must weigh the harm from data being leaked or altered during a disruption, not only from systems being down. These targets set the backup tiers in DO-POL-013.

| Critical process | Key ICT services | RTO |
| --- | --- | --- |
| Plant and pipeline operations | OT control systems, OT network | Must keep running; OT operates isolated from IT if IT fails |
| Crude export and terminal operations | Scheduling system, terminal OT | 24 hours |
| Finance, payroll and supplier payments | ERP | 24 hours |
| Staff communication | Email, phones, identity systems | 24 hours |

**3.2 ICT continuity plans.** The IT Manager must keep a written continuity plan for each Tier 1 service, setting out its RTO and RPO, the response and recovery steps, the capacity needed, the alternate site or Azure region, and contact lists. The ISSC must approve the plans each year.

**3.3 Crisis structure.** A Crisis Management Team chaired by the CEO directs the response to a major disruption. The CISO leads cyber response, the IT Manager leads ICT recovery, and the Head of OT Operations leads OT and safety decisions.

**3.4 Security during disruption**

1. The IT Manager must treat security systems, including SOC monitoring, Sentinel, firewalls and identity services, as Tier 1 services so they keep running during a disruption, as NCA ECC 3-1-3-1 requires.
2. Security controls must stay in place during disruption. Where one cannot, the CISO must approve a compensating control, such as paper approval logs or temporary accounts that expire within 7 days.
3. After a cyber attack, the Incident Response Lead must confirm a restored system is clean before it reconnects to the network.
4. The IT Manager must keep a way to communicate that does not depend on the Desert Oil network, such as satellite phones and a contact list held offline.

**3.5 Redundancy.** The IT Manager must run Tier 1 services with redundant components or a standby in a second data centre or Azure region, so a single failure does not stop them.

**3.6 Testing.** The IT Manager must test the continuity plans every 12 months through an exercise based on a wiper attack affecting IT and OT, and record lessons and actions within 10 working days.

## 4. Roles and responsibilities

| Role | Responsibility |
| --- | --- |
| IT Manager | Owns this policy; leads the business impact analysis, plans and tests |
| CEO | Chairs the Crisis Management Team |
| CISO | Leads cyber response; approves compensating controls |
| Head of OT Operations | Leads OT continuity and safety decisions |
| Business heads | Set the RTO and RPO for their processes |
| ISSC | Approves the continuity plans each year |

## 5. Compliance monitoring

| Activity | Frequency | Reviewer | Implementer |
| --- | --- | --- | --- |
| Review of this policy | Every 12 months (November) | Information Security Manager | IT Manager |
| Business impact analysis | Every 12 months (February) | CISO | IT Manager |
| ICT continuity plan review and ISSC approval | Every 12 months (March) | CEO | IT Manager |
| Continuity exercise (wiper scenario, IT and OT) | Every 12 months (April) | CISO | IT Manager |
| Exercise action tracking until closed | Every 3 months (Mar, Jun, Sep, Dec) | Information Security Manager | IT Manager |

## 6. Exceptions

Anyone who needs an exception must raise it in ServiceNow under DO-POL-001 section 6. The CISO decides, and an approved exception lasts at most 6 months. The IT Manager must list any Tier 1 service that cannot meet its RTO in the security risk register.

## 7. Enforcement

Failing to maintain or test a continuity plan leads to HR disciplinary action for employees, or action under the contract for contractors and vendors.

## 8. Related documents

DO-POL-001 Information Security Policy; DO-POL-006 Incident Management Policy; DO-POL-008 OT/ICS Security Policy; DO-POL-013 Backup and Recovery Policy.
