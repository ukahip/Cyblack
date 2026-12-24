# Sprint 5 — Ethical Hacking Tasks

**Target:** VulnBank — https://vulnbank.damnsec.com/  
**Assigned to:** All teams  
**Methodology:** OWASP Testing Guide · NIST SP 800-115 · PTES

---

## Task 0: Accessing Your Task
Set up access to the testing environment.

**Checklist:**
- [ ] Open browser and navigate to https://vulnbank.damnsec.com/
- [ ] Review engagement guidelines (scope, ethics, reporting)
- [ ] Read and understand the Penetration Testing Authorization document
- [ ] Read and understand the Penetration Testing Scope of Work

---

## Task 1: Penetration Testing Lab Setup and Scope of Work
Set up the penetration testing lab and understand the engagement scope.

**Objective:** Gain superuser access by identifying and exploiting vulnerabilities on the target server.

**Checklist:**
- [ ] Install VirtualBox
- [ ] Install Kali Linux VM
- [ ] Read and understand penetration testing authorization document
- [ ] Read and understand penetration testing scoping document

**Scope Constraints:**
- Testing limited to assets within vulnbank.damnsec.com
- Port scanning allowed (all open ports including port 3000)
- No Denial of Service or service-disrupting techniques
- No brute-forcing or excessive requests
- No data modification, deletion, or exfiltration
- No social engineering, physical security, or wireless testing
- Third-party providers (e.g., OpenAI) are out of scope

---

## Task 2: Reconnaissance and Web Enumeration
Scan and discover the attack surface.

**Checklist:**
- [ ] Find the open ports and services on the target host
- [ ] Browse the application and understand it
- [ ] Record your findings
- [ ] Discuss potential exploits, techniques, and strategies with the whole team

**Requirements:**
- Every team member must carry out reconnaissance individually
- Each member gives feedback on their findings to the team
- Document everything — reconnaissance is the most important phase

---

## Task 4: Web, AI and API Exploitation
Exploit vulnerabilities across frontend, backend API, and AI chatbot.

**Objectives:**
- Each team member must scan and exploit at least one vulnerability
- Document findings with evidence of exploitation
- Explain the impact of each attack
- Exploit weaknesses in the LLM chatbot (agentic functionalities)

**Checklist:**
- [ ] Frontend web exploitation
- [ ] API service exploitation
- [ ] AI functionality exploitation

**Deliverable:** Find, exploit, and report up to 10 impactful vulnerabilities. Attach any additional vulnerabilities found but not exploited in a full vulnerability report as an appendix to the team report.

---

## Task 5: Privilege Escalation
Escalate privileges in the application and infrastructure.

**Objective:** Gain ROOT access to the server.

**Checklist:**
- [ ] Escalate privileges within the application
- [ ] Escalate privileges within the infrastructure
- [ ] Report steps and explain findings

---

## Task 6: Reporting

### 6.1 Individual Report
Each team member submits their own findings.

**Must include:**
- Identified vulnerabilities
- Steps taken to discover and exploit vulnerabilities
- Proof-of-concept details
- Recommended mitigation strategies

### 6.2 Team Penetration Testing Report
Comprehensive team report submitted at the end of the engagement.

**Must include:**
- Executive summary
- Detailed findings with risk ratings
- Proof-of-concept exploits
- Recommended remediation steps
- Conclusion and next steps
- Full vulnerability report (appendix for unexploited findings)

---

## Task 7: SecOps Presentation (7 minutes)
Present the penetration testing engagement results to senior management.

**Audience:**
- Chief Information Security Officer (CISO)
- Chief Technology Officer (CTO)
- Head of IT Infrastructure
- Head of Security and Compliance
- Managers and Team Leads within IT

**Content:**
- [ ] Vulnerability management findings
- [ ] Results of investigations
- [ ] Summary of incident playbooks (refer to report/appendices)
- [ ] Recommendations (must be discussed and agreed by the team)

**Presentation Guidelines:**
- Use bullet points, not paragraphs
- Need-to-know information only — summarize where necessary
- Simple design always wins
- Relate to lessons learned throughout the internship
- Practice, practice, practice!

---

## Deliverables Summary

| # | Deliverable | Format | Status |
|---|------------|--------|--------|
| 1 | Individual pentest report | Document | Not started |
| 2 | Team pentest report | Document | Not started |
| 3 | SecOps presentation | Slides (7 min) | Not started |

---

## Testing Methodology Standards
- OWASP Web Security Testing Guide
- NIST SP 800-115 — Technical Guide to Information Security Testing
- PTES — Penetration Testing Execution Standard
