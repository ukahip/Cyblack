# DO-POL-006 Incident Management Policy

**Desert Oil** · Version 1.0 · Classification: Internal

## Document control

| Field | Detail |
| --- | --- |
| Document ID | DO-POL-006 |
| Title | Incident Management Policy |
| Version | 1.0 |
| Classification | Internal |
| Author | Incident Response Lead |
| Owner | SOC Manager |
| Reviewer | Information Security Manager |
| Approver | Chief Information Security Officer (CISO) |
| Effective date | 16 November 2026 |
| Current review date | 16 November 2026 |
| Next review date | 16 November 2027 |
| ISO 27002:2022 domain | 5 Organizational controls |
| ISO 27002:2022 sub-domain | Information security event management |
| ISO 27002:2022 controls | 5.24 Information security incident management planning and preparation (primary); 5.25 Assessment and decision on information security events; 5.26 Response to information security incidents; 5.27 Learning from information security incidents; 5.28 Collection of evidence; 6.8 Information security event reporting |
| Regulatory mapping | NCA ECC-2:2024 subdomain 2-13 Cybersecurity Incident and Threat Management; PDPL Implementing Regulations (personal data breach notice to SDAIA within 72 hours) |

**Version history**

| Version | Date | Change | By |
| --- | --- | --- | --- |
| 0.1 | 10 November 2026 | First draft | Incident Response Lead |
| 1.0 | 16 November 2026 | Approved for release | CISO |

## 1. Purpose

This policy sets how Desert Oil reports, assesses, contains and learns from security incidents across IT, OT and cloud, so that each incident gets a quick, consistent response and harm to people, plants and data is limited.

## 2. Scope

This policy applies to all employees, contractors and vendor staff, and to every security event and incident affecting Desert Oil information, systems or OT, including those at suppliers that hold Desert Oil data.

## 3. Policy statements

**3.1 Reporting**

1. Anyone who sees or suspects a security event must report it to the SOC at once, by the Report Phishing button, the SOC phone line or a ServiceNow security ticket.
2. Staff must not investigate, delete evidence or contact the attacker themselves.

**3.2 Assessment.** The SOC must triage each report within 30 minutes and record it in ServiceNow with a severity:

| Severity | Example | Escalate to |
| --- | --- | --- |
| Critical | Wiper or ransomware spreading; OT process affected; Secret data stolen | CISO within 1 hour; Head of OT Operations at once if OT is involved |
| High | Confirmed account takeover; malware on a server | SOC Manager within 2 hours |
| Medium | Malware stopped on one laptop; phishing email clicked | Incident Response Lead same working day |
| Low | Phishing reported but not clicked | Handled by SOC analyst |

**3.3 Response**

1. The Incident Response Lead must contain, remove the cause and restore service using the incident response plan and its playbooks.
2. In OT, the Incident Response Lead must agree containment steps with the Head of OT Operations first, so that safety systems keep running.
3. The CISO must escalate a Critical incident that stops operations to the Crisis Management Team chaired by the CEO, which decides whether to start continuity plans.

**3.4 External notification**

1. The CISO must report cybersecurity incidents to the National Cybersecurity Authority (NCA) as NCA ECC 2-13 requires.
2. If personal data is involved, the DPO must decide on notice and, where required, notify SDAIA within 72 hours of becoming aware of the breach.
3. The Incident Response Lead must coordinate with affected suppliers, who must report incidents to the SOC within 24 hours under DO-POL-009.

**3.5 Evidence.** The Incident Response Lead must preserve logs, disk images and memory captures as hash-verified copies with a chain-of-custody record, so the evidence can be used in disciplinary or legal action.

**3.6 Learning.** The Incident Response Lead must hold a post-incident review within 10 working days of closing a High or Critical incident. The lead must track its actions in ServiceNow until closed. The Information Security Manager must add root causes and control weaknesses to the security risk register, and the GRC Analyst must use the lessons in awareness training. The SOC Manager's incident metrics must include counts, types and costs.

**3.7 Readiness.** The Incident Response Lead must test the incident response plan through a tabletop exercise every 6 months, including at least one OT scenario each year. SOC and incident response staff must complete incident handling training every 12 months.

## 4. Roles and responsibilities

| Role | Responsibility |
| --- | --- |
| SOC Manager | Owns this policy; runs the SOC and Sentinel |
| Incident Response Lead | Leads response, evidence and exercises |
| CISO | Declares Critical incidents; reports to the NCA and the CEO |
| DPO | Decides on and sends personal data breach notices |
| Head of OT Operations | Approves OT containment steps |
| All staff | Report events at once |

## 5. Compliance monitoring

| Activity | Frequency | Reviewer | Implementer |
| --- | --- | --- | --- |
| Review of this policy and the incident response plan | Every 12 months (November) | Information Security Manager | SOC Manager |
| Incident response tabletop exercise | Every 6 months (Apr, Oct) | CISO | Incident Response Lead |
| Incident metrics report (counts, triage time, escalation time, NCA and SDAIA notices sent on time) | Every month | CISO | SOC Manager |
| Check that post-incident reviews and actions are closed | Every 3 months (Mar, Jun, Sep, Dec) | Information Security Manager | Incident Response Lead |
| Incident handling training completion for SOC and incident response staff | Every 12 months (December) | Information Security Manager | SOC Manager |

## 6. Exceptions

No exception is allowed to the duty to report an incident. Other exceptions follow DO-POL-001 section 6.

## 7. Enforcement

Failing to report a known incident, or destroying evidence, leads to HR disciplinary action for employees, or action under the contract for contractors and vendors.

## 8. Related documents

DO-POL-001 Information Security Policy; DO-POL-002 Information Classification Policy; DO-POL-008 OT/ICS Security Policy; DO-POL-009 Supplier Security Policy; Desert Oil incident response plan and playbooks.
