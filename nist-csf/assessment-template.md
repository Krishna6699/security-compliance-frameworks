# NIST Cybersecurity Framework 2.0 — Security Assessment Template

**Organization:** Yayas Elite Cleaners (Simulated Small Business)
**Assessment Date:** 2025-Q4
**Assessor:** Rama Krishna Jujjuri, Cybersecurity Analyst
**Framework Version:** NIST CSF 2.0
**Scope:** IT infrastructure, cloud services, customer data handling

---

## Assessment Overview

This assessment evaluates the organization's cybersecurity posture across the six NIST CSF 2.0 core functions: **Govern, Identify, Protect, Detect, Respond, and Recover.**

Each control is rated:
- ✅ **Implemented** — Control is fully in place
- ⚠️ **Partial** — Control exists but is incomplete or inconsistent
- ❌ **Not Implemented** — Control is absent
- 🔵 **N/A** — Not applicable to this environment

---

## 1. GOVERN (GV)

*Establishes and monitors the organization's cybersecurity risk management strategy, expectations, and policy.*

| Control ID | Control Description | Status | Notes |
|---|---|---|---|
| GV.OC-01 | Organizational cybersecurity policy is established | ⚠️ Partial | Informal policies exist; not formally documented |
| GV.OC-02 | Organizational cybersecurity roles are defined | ❌ Not Implemented | No dedicated security role assigned |
| GV.OC-03 | Legal and regulatory requirements are understood | ⚠️ Partial | Owner aware of basic requirements; no formal review |
| GV.RM-01 | Risk management process is established | ❌ Not Implemented | No formal risk register or treatment plan |
| GV.RM-02 | Risk appetite and tolerance are defined | ❌ Not Implemented | Not documented |
| GV.SC-01 | Cybersecurity supply chain risk is managed | ⚠️ Partial | Key vendors identified; no formal vetting process |

**Function Score: 2/6 controls implemented or partial**

---

## 2. IDENTIFY (ID)

*Develops organizational understanding to manage cybersecurity risk to systems, assets, data, and capabilities.*

| Control ID | Control Description | Status | Notes |
|---|---|---|---|
| ID.AM-01 | Physical devices and systems are inventoried | ⚠️ Partial | Informal list exists; not maintained regularly |
| ID.AM-02 | Software platforms and applications are inventoried | ❌ Not Implemented | No software inventory |
| ID.AM-03 | Organizational communication and data flows are mapped | ❌ Not Implemented | Data flow not documented |
| ID.AM-05 | Resources are prioritized based on classification | ❌ Not Implemented | No data classification scheme |
| ID.BE-01 | Organization's role in supply chain is identified | ✅ Implemented | Vendor relationships are known |
| ID.GV-01 | Organizational cybersecurity policy is established | ⚠️ Partial | Basic IT policy exists informally |
| ID.RA-01 | Asset vulnerabilities are identified and documented | ❌ Not Implemented | No vulnerability scanning performed |
| ID.RA-02 | Cyber threat intelligence is received | ❌ Not Implemented | No threat intel feeds or subscriptions |
| ID.RA-03 | Threats (internal/external) are identified | ⚠️ Partial | Basic awareness; not formally analyzed |
| ID.RM-01 | Risk management processes are established | ❌ Not Implemented | No formal process |

**Function Score: 2/10 controls implemented or partial**

---

## 3. PROTECT (PR)

*Develops and implements appropriate safeguards to ensure delivery of critical infrastructure services.*

| Control ID | Control Description | Status | Notes |
|---|---|---|---|
| PR.AA-01 | Identities and credentials are managed | ⚠️ Partial | Shared accounts in use; no MFA on all systems |
| PR.AA-02 | Remote access is managed | ⚠️ Partial | VPN used inconsistently |
| PR.AA-03 | Users, devices, and assets are authenticated | ⚠️ Partial | Password-only auth on most systems |
| PR.AA-05 | Access permissions are managed | ❌ Not Implemented | No least-privilege model; admin accounts over-provisioned |
| PR.AT-01 | Security awareness training is provided | ❌ Not Implemented | No formal training program |
| PR.DS-01 | Data-at-rest is protected | ⚠️ Partial | Some drives encrypted; inconsistent |
| PR.DS-02 | Data-in-transit is protected | ✅ Implemented | HTTPS in use for all web services |
| PR.DS-10 | Data is managed throughout its lifecycle | ❌ Not Implemented | No data retention or disposal policy |
| PR.IP-01 | Baseline configuration is established | ❌ Not Implemented | No configuration baseline documented |
| PR.IR-01 | Response plans are in place | ❌ Not Implemented | No incident response plan |
| PR.PS-01 | Security policies for assets are established | ❌ Not Implemented | No formal policy documentation |

**Function Score: 2/11 controls implemented or partial**

---

## 4. DETECT (DE)

*Develops and implements appropriate activities to identify the occurrence of a cybersecurity event.*

| Control ID | Control Description | Status | Notes |
|---|---|---|---|
| DE.AE-01 | Network operations baseline is established | ❌ Not Implemented | No network monitoring in place |
| DE.AE-02 | Events are analyzed to understand attack targets | ❌ Not Implemented | No SIEM or log aggregation |
| DE.AE-03 | Event data is collected and correlated | ❌ Not Implemented | Logs exist on individual systems only |
| DE.AE-06 | Information on adverse events is provided | ❌ Not Implemented | No alerting mechanism |
| DE.CM-01 | Networks are monitored to detect events | ❌ Not Implemented | No IDS/IPS deployed |
| DE.CM-03 | Personnel activity is monitored | ❌ Not Implemented | No user activity monitoring |
| DE.CM-06 | External service provider activity is monitored | ❌ Not Implemented | No vendor access logging |
| DE.CM-09 | Computing hardware and software are monitored | ⚠️ Partial | Basic antivirus only |

**Function Score: 0.5/8 controls — critical gap area**

---

## 5. RESPOND (RS)

*Develops and implements appropriate activities to take action regarding a detected cybersecurity incident.*

| Control ID | Control Description | Status | Notes |
|---|---|---|---|
| RS.MA-01 | Incidents are declared and triaged | ❌ Not Implemented | No formal triage process |
| RS.MA-02 | Incidents are escalated or resolved | ❌ Not Implemented | No escalation path defined |
| RS.AN-03 | Analysis is performed on incidents | ❌ Not Implemented | No forensic capability |
| RS.CO-02 | Internal stakeholders are notified of incidents | ⚠️ Partial | Informal verbal notification only |
| RS.CO-03 | External stakeholders are notified of incidents | ❌ Not Implemented | No breach notification procedure |
| RS.MI-01 | Incidents are contained | ❌ Not Implemented | No containment playbooks |

**Function Score: 0.5/6 controls — critical gap area**

---

## 6. RECOVER (RC)

*Develops and implements appropriate activities to maintain plans for resilience and restore any capabilities impaired by a cybersecurity incident.*

| Control ID | Control Description | Status | Notes |
|---|---|---|---|
| RC.RP-01 | Recovery plan is executed during or after an incident | ❌ Not Implemented | No recovery plan exists |
| RC.RP-02 | Recovery strategies are updated | ❌ Not Implemented | N/A — no plan to update |
| RC.RP-03 | Recovery activities are communicated | ❌ Not Implemented | No communication plan |
| RC.RP-05 | Recovery plan is tested | ❌ Not Implemented | Never tested |
| RC.CO-03 | Recovery activities are communicated to stakeholders | ❌ Not Implemented | No procedure in place |

**Function Score: 0/5 controls — critical gap area**

---

## Overall Assessment Summary

| Function | Controls Assessed | Implemented/Partial | Score |
|---|---|---|---|
| Govern | 6 | 2 | 33% |
| Identify | 10 | 2 | 20% |
| Protect | 11 | 4 | 36% |
| Detect | 8 | 1 | 13% |
| Respond | 6 | 1 | 17% |
| Recover | 5 | 0 | 0% |
| **Total** | **46** | **10** | **22%** |

---

## Key Risk Findings

1. **No incident response capability** — The organization has no plan to detect, contain, or recover from a cyberattack
2. **Weak identity controls** — Shared accounts and lack of MFA create significant credential theft risk
3. **Zero monitoring** — No SIEM, IDS, or log aggregation means attacks would go undetected
4. **No security awareness training** — Employees are the primary attack vector with no phishing defense
5. **No data classification** — Customer PII is not identified, protected, or tracked

---

*See `gap-analysis.md` for detailed current vs. target state mapping.*
*See `remediation-roadmap.md` for prioritized remediation steps.*
