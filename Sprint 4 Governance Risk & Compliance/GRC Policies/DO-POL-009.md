# DO-POL-009 Supplier Security Policy

**Desert Oil** · Version 1.0 · Classification: Internal

## Document control

| Field | Detail |
| --- | --- |
| Document ID | DO-POL-009 |
| Title | Supplier Security Policy |
| Version | 1.0 |
| Classification | Internal |
| Author | GRC Analyst |
| Owner | Procurement Manager |
| Reviewer | Information Security Manager |
| Approver | Chief Information Security Officer (CISO) |
| Effective date | 16 November 2026 |
| Current review date | 16 November 2026 |
| Next review date | 16 November 2027 |
| ISO 27002:2022 domain | 5 Organizational controls |
| ISO 27002:2022 sub-domain | Supplier relationships security |
| ISO 27002:2022 controls | 5.19 Information security in supplier relationships (primary); 5.20 Addressing information security within supplier agreements; 5.21 Managing information security in the ICT supply chain; 5.22 Monitoring, review and change management of supplier services |
| Regulatory mapping | NCA ECC-2:2024 subdomain 4-1 Third-Party Cybersecurity |

**Version history**

| Version | Date | Change | By |
| --- | --- | --- | --- |
| 0.1 | 10 November 2026 | First draft | GRC Analyst |
| 1.0 | 16 November 2026 | Approved for release | CISO |

## 1. Purpose

This policy sets the security rules for choosing, contracting, monitoring and leaving suppliers, so that a supplier's weakness does not become a way into Desert Oil.

## 2. Scope

This policy covers every supplier that accesses Desert Oil systems, holds Desert Oil information, or provides IT, OT, cloud or managed security services. It covers their subcontractors as well.

## 3. Policy statements

**3.1 Supplier tiers.** The Procurement Manager must record each supplier's tier in the supplier register:

| Tier | Meaning | Security assessment |
| --- | --- | --- |
| High | Access to OT, Secret data, or provides managed or outsourced IT or security services | Before contract, then every 12 months |
| Medium | Access to corporate IT or Restricted data | Before contract, then at renewal |
| Low | No system access and no data beyond Public | Not needed |

**3.2 Before contract.** High and medium tier suppliers must complete the Desert Oil security questionnaire, reviewed by the Information Security Manager, before the contract is signed. The supplier must fix the risks found, or the CISO must formally accept them.

**3.3 Contract terms.** Contracts with high and medium tier suppliers must include:

1. Non-disclosure terms, the classification level of each type of Desert Oil data the supplier will handle, and secure return or deletion of that data when the contract ends.
2. A duty to follow Desert Oil security policies and Saudi laws that apply.
3. A duty to report any security incident affecting Desert Oil to the Desert Oil SOC within 24 hours.
4. Desert Oil's right to audit the supplier's security.
5. For managed monitoring or operations services using remote access, a duty to run the service from inside Saudi Arabia, as NCA ECC 4-1-3 requires.
6. For high tier suppliers, a duty to keep a tested continuity plan for the service, and to give Desert Oil 30 days' notice before changing a subcontractor or the location of a service that handles Desert Oil data.
7. A named security contact; background screening of supplier staff with OT or Secret access; prompt reporting of vulnerabilities in products they deliver; and, for software products, a list of the software components used.

**3.4 Monitoring suppliers.** Contract owners must review each high tier supplier's service and security reports every 3 months and record the review in the supplier register. The Information Security Manager must risk-assess changes notified under 3.3 item 6 before they take effect.

**3.5 Supplier access.** Supplier staff must use named accounts under DO-POL-003, and OT access under DO-POL-008. The IAM Specialist must set these accounts to end on the contract end date.

**3.6 Ending a contract.** The Procurement Manager must have supplier access removed within 24 hours of the contract end and obtain written confirmation that Desert Oil data was returned or deleted.

## 4. Roles and responsibilities

| Role | Responsibility |
| --- | --- |
| Procurement Manager | Owns this policy and the supplier register; makes sure contract terms are included |
| Information Security Manager | Reviews questionnaires and reassessments |
| CISO | Accepts supplier risks that cannot be fixed |
| IAM Specialist | Creates and removes supplier accounts |
| Contract owners | Monitor the supplier's service and report concerns |

## 5. Compliance monitoring

| Activity | Frequency | Reviewer | Implementer |
| --- | --- | --- | --- |
| Review of this policy | Every 12 months (November) | Information Security Manager | Procurement Manager |
| High-tier supplier security reassessment | Every 12 months (September) | Information Security Manager | Procurement Manager |
| Supplier register, supplier account and high tier service report review | Every 3 months (Mar, Jun, Sep, Dec) | Information Security Manager | Procurement Manager |

## 6. Exceptions

Anyone who needs an exception must raise it in ServiceNow under DO-POL-001 section 6. The CISO decides, and an approved exception lasts at most 6 months.

## 7. Enforcement

HR handles a Desert Oil employee who signs a supplier contract without the required security steps through the disciplinary process. If a supplier breaks its security terms, the Procurement Manager may suspend its access and end the contract.

## 8. Related documents

DO-POL-001 Information Security Policy; DO-POL-003 Identity Management and Access Control Policy; DO-POL-006 Incident Management Policy; DO-POL-008 OT/ICS Security Policy; DO-POL-010 Cloud Security Policy.
