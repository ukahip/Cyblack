# DO-POL-008 OT/ICS Security Policy

**Desert Oil** · Version 1.0 · Classification: Internal

## Document control

| Field | Detail |
| --- | --- |
| Document ID | DO-POL-008 |
| Title | OT/ICS Security Policy |
| Version | 1.0 |
| Classification | Internal |
| Author | OT Security Engineer |
| Owner | Head of OT Operations |
| Reviewer | Information Security Manager |
| Approver | Chief Information Security Officer (CISO) |
| Effective date | 16 November 2026 |
| Current review date | 16 November 2026 |
| Next review date | 16 November 2027 |
| ISO 27002:2022 domain | 8 Technological controls |
| ISO 27002:2022 sub-domain | System and network security |
| ISO 27002:2022 controls | 8.22 Segregation of networks (primary); 8.20 Networks security; 8.16 Monitoring activities |
| Regulatory mapping | NCA Operational Technology Cybersecurity Controls (OTCC-1:2022) |

**Version history**

| Version | Date | Change | By |
| --- | --- | --- | --- |
| 0.1 | 10 November 2026 | First draft | OT Security Engineer |
| 1.0 | 16 November 2026 | Approved for release | CISO |

## 1. Purpose

This policy sets how Desert Oil separates and controls the networks of the control systems that run its plants, terminals and pipelines, and who may connect to them. A breach there can stop production, damage equipment or hurt people, so Desert Oil puts safety and availability first in OT.

## 2. Scope

This policy covers all operational technology (OT) at Desert Oil sites: SCADA, distributed control systems (DCS), programmable logic controllers (PLCs), safety instrumented systems (SIS), operator screens (HMIs), engineering workstations and the networks joining them. It applies to employees, contractors and vendor staff who work on or connect to OT.

## 3. Policy statements

**3.1 Network zones**

1. The OT Security Engineer must split OT networks into zones by function and site, and keep them separate from the corporate IT network.
2. All traffic between IT and OT must pass through firewalls in an IT/OT demilitarised zone (DMZ). Firewall rules must deny all traffic not explicitly allowed.
3. OT systems must have no direct connection to the internet.
4. Safety instrumented systems must sit in their own zone, with no remote access.
5. Staff must not use wireless networks in OT zones unless the Head of OT Operations approves, and the OT Security Engineer must route any approved wireless link through a firewall as an external connection.
6. During an attack, the OT Security Engineer may cut the IT/OT DMZ link to isolate OT, with approval from the Head of OT Operations or the shift supervisor.

**3.2 Remote access**

1. Remote access to OT, for staff or vendors, must go only through the approved jump host in the DMZ, using MFA.
2. The Head of OT Operations or the shift supervisor must approve each remote session, and the OT Security Engineer must limit it to the agreed time and record it.
3. The OT Security Engineer must keep vendor remote access accounts disabled until a session is approved.

**3.3 Assets and changes**

1. The OT Security Engineer must keep an inventory of all OT assets, including firmware versions and network location.
2. The OT Security Engineer must test patches and changes in the OT test environment, and the OT change board must approve them before they go live.
3. Staff must scan removable media at the site scanning kiosk before connecting it to any OT device.
4. The OT Security Engineer must back up PLC programs and system configurations after each change and keep the backups offline.
5. The OT Security Engineer must keep OT network diagrams and device configurations up to date, and update them after every change.
6. The OT Security Engineer must harden OT network devices to the Desert Oil OT baseline, with insecure protocols such as Telnet disabled where the equipment allows.
7. The OT Security Engineer must check the vendor hash or digital signature of firmware and software before installing it on any OT device.

**3.4 Monitoring.** Passive OT network sensors must send alerts to Microsoft Sentinel, and the SOC must handle OT alerts under DO-POL-006.

## 4. Roles and responsibilities

| Role | Responsibility |
| --- | --- |
| Head of OT Operations | Owns this policy; approves remote sessions and OT changes |
| OT Security Engineer | Designs zones and firewall rules; keeps the inventory; runs reviews |
| SOC Manager | Monitors OT alerts in Sentinel |
| Vendors and contractors | Connect to OT only as set out in 3.2 |

## 5. Compliance monitoring

| Activity | Frequency | Reviewer | Implementer |
| --- | --- | --- | --- |
| Review of this policy | Every 12 months (November) | Information Security Manager | Head of OT Operations |
| OT zone, firewall rule and network diagram review | Every 6 months (Jun, Dec) | Information Security Manager | OT Security Engineer |
| OT asset inventory review | Every 6 months (Jun, Dec) | Head of OT Operations | OT Security Engineer |
| OT remote access account and session log review | Every 3 months (Mar, Jun, Sep, Dec) | Information Security Manager | OT Security Engineer |

## 6. Exceptions

Exceptions follow DO-POL-001 section 6, and the Head of OT Operations must approve them as well as the CISO. The OT Security Engineer must isolate any legacy device that cannot be patched in its own zone and list it in the security risk register.

## 7. Enforcement

Connecting an unapproved device or remote tool to OT leads to HR disciplinary action for employees, or action under the contract for contractors and vendors. The OT Security Engineer removes the device or account at once.

## 8. Related documents

DO-POL-001 Information Security Policy; DO-POL-004 Privileged Account Policy; DO-POL-006 Incident Management Policy; DO-POL-009 Supplier Security Policy.
