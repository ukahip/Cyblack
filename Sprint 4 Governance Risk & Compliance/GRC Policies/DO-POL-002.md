# DO-POL-002 Information Classification Policy

Nov 16, 2026 · @Orion

**Desert Oil** · Version 1.0 · Classification: Internal

## Document control

| Field | Detail |
| --- | --- |
| Document ID | DO-POL-002 |
| Title | Information Classification Policy |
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
| ISO 27002:2022 sub-domain | Information protection |
| ISO 27002:2022 controls | 5.12 Classification of information (primary); 5.13 Labelling of information; 5.14 Information transfer |
| Regulatory mapping | NCA ECC-2:2024 subdomain 2-7 Data and Information Protection; NDMO data classification levels; Personal Data Protection Law (PDPL) |

**Version history**

| Version | Date | Change | By |
| --- | --- | --- | --- |
| 0.1 | 10 November 2026 | First draft | GRC Analyst |
| 1.0 | 16 November 2026 | Approved for release | CISO |

## 1. Purpose

This policy sets how Desert Oil classifies, labels and handles information so that each item gets protection that matches the harm its loss would cause.

## 2. Scope

This policy applies to all Desert Oil employees, contractors and vendor staff, and to all information Desert Oil creates, receives or holds: electronic, paper, verbal, and OT data such as control system configurations and network diagrams.

## 3. Policy statements

**3.1 Classification levels.** Desert Oil uses the four NDMO levels:

| Level | Harm if disclosed | Desert Oil examples |
| --- | --- | --- |
| Top Secret | Grave harm to national interests or safety | Reserves data, security designs of critical plants and pipelines |
| Secret | Serious harm to Desert Oil or national interests | Board papers, OT network diagrams, incident reports, unreleased financial results |
| Restricted | Limited harm to Desert Oil, staff or partners | Internal procedures, contracts, staff and customer personal data |
| Public | No harm | Published annual reports, press releases, job adverts |

**3.2 Classifying.** The information owner must classify information when it is created or received. Staff must handle information with no label as Restricted until the owner classifies it. Information owners must classify personal data as Restricted or higher.

**3.3 Labelling.** Staff must apply the Microsoft Purview sensitivity label that matches the level to every email and document. Paper documents must show the level in the header of each page. The DPO must list systems and OT devices that cannot carry a label, with their level, in the information asset register. Public information does not need a label. Reports, exports and printouts that systems produce from Secret or Top Secret data must carry that level.

**3.4 Handling.**

1. Staff must encrypt Secret and Top Secret information in storage and in transfer, and share it only with named people the owner has approved.
2. Restricted information may be shared inside Desert Oil on a need-to-know basis. Sharing it outside Desert Oil needs a signed non-disclosure agreement.
3. Restricted or higher information must not be sent to personal email, personal cloud storage or unapproved AI tools.
4. Staff must shred paper marked Restricted or higher or put it in the confidential waste bins. IT must wipe or destroy media holding it and record the disposal in ServiceNow.

**3.5 Reclassifying.** Only the information owner may lower a level, and they must record the change in the information asset register.

## 4. Roles and responsibilities

| Role | Responsibility |
| --- | --- |
| DPO | Owns this policy and the information asset register; checks that personal data is classified correctly |
| Information owners (heads of department) | Classify their information and review the levels every 12 months |
| Information Security Manager | Runs label spot checks and reports results to the CISO |
| IT Manager | Configures Purview labels and data loss prevention rules |
| All staff | Label and handle information as set out in section 3 |

## 5. Compliance monitoring

| Activity | Frequency | Reviewer | Implementer |
| --- | --- | --- | --- |
| Review of this policy | Every 12 months (November) | Information Security Manager | DPO |
| Information asset register and classification review | Every 12 months (September) | DPO | Information owners |
| Label spot check on a sample of documents and emails | Every 3 months (Mar, Jun, Sep, Dec) | DPO | Information Security Manager |

## 6. Exceptions

Anyone who needs an exception must raise it in ServiceNow under DO-POL-001 section 6. The CISO decides, and an approved exception lasts at most 6 months.

## 7. Enforcement

Mislabelling or mishandling information leads to HR disciplinary action for employees, or action under the contract for contractors and vendors. Staff must also report any disclosure of Restricted or higher information as an incident under DO-POL-006.

## 8. Related documents

DO-POL-001 Information Security Policy; DO-POL-005 AI Policy; DO-POL-006 Incident Management Policy; DO-POL-007 Clear Desk and Clear Screen Policy; Desert Oil information asset register.
