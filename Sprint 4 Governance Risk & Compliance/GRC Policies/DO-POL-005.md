# DO-POL-005 AI Policy

**Desert Oil** · Version 1.0 · Classification: Internal

## Document control

| Field | Detail |
| --- | --- |
| Document ID | DO-POL-005 |
| Title | AI Policy |
| Version | 1.0 |
| Classification | Internal |
| Author | GRC Analyst |
| Owner | Data Protection Officer (DPO) |
| Reviewer | Information Security Manager |
| Approver | Chief Information Security Officer (CISO) |
| Effective date | 16 November 2026 |
| Current review date | 16 November 2026 |
| Next review date | 16 November 2027 |
| ISO 27002:2022 domain | 5 Organizational controls |
| ISO 27002:2022 sub-domain | Asset management; Information protection |
| ISO 27002:2022 controls | 5.10 Acceptable use of information and other associated assets (primary); 5.34 Privacy and protection of PII; 5.31 Legal, statutory, regulatory and contractual requirements; 8.12 Data leakage prevention |
| Regulatory mapping | Personal Data Protection Law (PDPL); SDAIA AI Ethics Principles; NCA ECC-2:2024 subdomain 2-7 Data and Information Protection |

ISO 27002:2022 has no control written for AI, so this policy applies the acceptable use, privacy and data leakage controls to AI tools.

**Version history**

| Version | Date | Change | By |
| --- | --- | --- | --- |
| 0.1 | 10 November 2026 | First draft | GRC Analyst |
| 1.0 | 16 November 2026 | Approved for release | CISO |

## 1. Purpose

This policy sets how Desert Oil staff may use artificial intelligence (AI) tools, so that Desert Oil gains from them without leaking information, breaking the PDPL or letting unchecked AI output drive business or safety decisions.

## 2. Scope

This policy applies to all employees, contractors and vendor staff, and to every AI tool used for Desert Oil work: chat assistants, coding assistants, AI features inside other software, and AI models Desert Oil builds or buys, including any used with OT data.

## 3. Policy statements

**3.1 Approved tools**

1. Staff may use only the AI tools listed in the Desert Oil AI register, such as Microsoft 365 Copilot in the Desert Oil tenant.
2. A new AI tool, or a new use of an approved tool with Secret or personal data, must have a risk assessment and approval from the DPO and the CISO before use.
3. Suppliers must tell Desert Oil before they use AI on Desert Oil data, and must follow this policy.

**3.2 Data in AI tools**

1. Staff must not enter Restricted, Secret or Top Secret information or personal data into any AI tool outside the AI register.
2. Staff must not enter Secret or Top Secret information into any AI tool unless the DPO and CISO approved that tool for that level.
3. The IT Manager must configure data loss prevention rules that block upload of labelled Restricted or higher content to AI websites not on the register.

**3.3 Using AI output**

1. A person must check AI output before it is used in a decision, sent outside Desert Oil or added to a system.
2. AI must not make a final decision about a person, such as hiring, pay or discipline, without DPO approval and human review.
3. AI must not control or change OT systems. AI tools that analyse OT data need approval from the Head of OT Operations and the OT Security Engineer must test them away from live systems first.
4. AI-generated code must pass the same review and testing as code written by people.

**3.4 AI register.** The DPO must keep the AI register, listing each tool, its owner, approved data levels and approved uses, and review it every 6 months.

**3.5 Monitoring.** Desert Oil monitors use of AI websites through data loss prevention rules and web logs. Staff are told about this monitoring in the annual awareness training.

## 4. Roles and responsibilities

| Role | Responsibility |
| --- | --- |
| DPO | Owns this policy and the AI register; checks PDPL compliance |
| CISO | Approves new AI tools with the DPO |
| IT Manager | Runs data loss prevention rules and blocks unapproved AI sites |
| Information Security Manager | Reviews the data loss prevention reports |
| All staff | Use only approved tools and check AI output |

## 5. Compliance monitoring

| Activity | Frequency | Reviewer | Implementer |
| --- | --- | --- | --- |
| Review of this policy | Every 12 months (November) | Information Security Manager | DPO |
| AI register review | Every 6 months (Jan, Jul) | CISO | DPO |
| Data loss prevention report on AI websites | Every month | Information Security Manager | IT Manager |
| AI rules included in awareness training | Every 12 months (January) | DPO | HR Manager |

## 6. Exceptions

Anyone who needs an exception must raise it in ServiceNow under DO-POL-001 section 6. The CISO decides, and an approved exception lasts at most 6 months. An exception involving personal data also needs DPO approval.

## 7. Enforcement

Entering restricted information or personal data into an unapproved AI tool leads to HR disciplinary action for employees, or action under the contract for contractors and vendors. The person must also report it as an incident under DO-POL-006.

## 8. Related documents

DO-POL-001 Information Security Policy; DO-POL-002 Information Classification Policy; DO-POL-006 Incident Management Policy; DO-POL-009 Supplier Security Policy; Desert Oil AI register.
