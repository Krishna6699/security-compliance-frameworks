# NIST CSF 2.0 — Gap Analysis

**Organization:** Yayas Elite Cleaners (Simulated)
**Date:** 2025-Q4
**Purpose:** Map current security state to NIST CSF 2.0 target state and identify gaps requiring remediation

---

## How to Read This Document

- **Current State** — What the organization has today
- **Target State** — What NIST CSF 2.0 recommends at a baseline maturity level
- **Gap** — The difference between current and target
- **Priority** — Critical / High / Medium / Low based on risk impact

---

## 1. GOVERN

| Area | Current State | Target State | Gap | Priority |
|---|---|---|---|---|
| Security Policy | Informal, undocumented rules | Formal written policy reviewed annually | No documented policy | High |
| Security Roles | Owner handles all IT informally | Defined CISO or security lead role | No accountable security owner | High |
| Risk Management | No formal process | Documented risk register with treatment plans | Risk register does not exist | Critical |
| Vendor Management | Vendors selected on cost only | Vendors assessed for security posture before onboarding | No security vendor vetting | Medium |

---

## 2. IDENTIFY

| Area | Current State | Target State | Gap | Priority |
|---|---|---|---|---|
| Asset Inventory | Informal list on paper | CMDB with all hardware, software, and data assets | No structured inventory | High |
| Data Classification | All data treated equally | PII, financial, and operational data labeled and tracked | No classification scheme | Critical |
| Vulnerability Management | No scanning | Quarterly vulnerability scans with tracked remediation | Zero scanning capability | Critical |
| Threat Intelligence | No feeds or subscriptions | At minimum, CISA alerts and free threat intel feeds | No threat visibility | High |
| Risk Assessment | Never performed | Annual risk assessment with documented findings | Never assessed | Critical |

---

## 3. PROTECT

| Area | Current State | Target State | Gap | Priority |
|---|---|---|---|---|
| MFA | Not enabled | MFA on all remote access and admin accounts | MFA absent on critical systems | Critical |
| Least Privilege | Admin accounts used daily | Role-based access; admin accounts used only when necessary | Over-privileged accounts in use | Critical |
| Security Awareness | No training | Annual phishing simulation + security awareness training | No training program | High |
| Endpoint Protection | Basic AV only | EDR with real-time behavioral detection | No EDR deployed | High |
| Data Encryption | Inconsistent | All sensitive data encrypted at rest and in transit | Inconsistent encryption | High |
| Patch Management | Ad-hoc | Monthly patching cycle with tracked compliance | No formal patch cadence | High |
| Configuration Baseline | None | CIS benchmark-aligned baseline for all systems | No baseline established | Medium |

---

## 4. DETECT

| Area | Current State | Target State | Gap | Priority |
|---|---|---|---|---|
| Log Collection | Logs on individual devices only | Centralized log aggregation (SIEM) | No centralized logging | Critical |
| Alerting | No alerts | Automated alerting on key security events | No detection capability | Critical |
| Network Monitoring | None | IDS/IPS or NDR on network perimeter | No network visibility | Critical |
| User Activity Monitoring | None | Audit logs for privileged user actions | No user monitoring | High |
| Threat Detection | None | SIEM rules for common attack patterns | No detection rules | Critical |

---

## 5. RESPOND

| Area | Current State | Target State | Gap | Priority |
|---|---|---|---|---|
| Incident Response Plan | None | Documented IR plan tested annually | IR plan does not exist | Critical |
| Escalation Procedures | None | Defined escalation path with contact list | No escalation path | Critical |
| Containment Playbooks | None | Playbooks for ransomware, phishing, data breach | No playbooks | Critical |
| Breach Notification | Unknown | Documented procedure meeting legal obligations | No notification procedure | Critical |
| Post-Incident Review | None | Lessons learned documented after every incident | No review process | High |

---

## 6. RECOVER

| Area | Current State | Target State | Gap | Priority |
|---|---|---|---|---|
| Backup Strategy | Inconsistent manual backups | Automated backups tested quarterly | No tested backup process | Critical |
| Recovery Time Objective | Undefined | RTO defined and tested for critical systems | No RTO defined | High |
| Business Continuity Plan | None | BCP covering key business processes | No BCP | High |
| Recovery Testing | Never | Annual tabletop or simulation exercise | Never tested | High |

---

## Gap Summary by Priority

| Priority | Count | Examples |
|---|---|---|
| Critical | 12 | Risk register, MFA, SIEM, IR plan, backups |
| High | 11 | Patch management, security training, EDR |
| Medium | 3 | Config baseline, vendor vetting |
| Low | 0 | — |

---

## Maturity Level Mapping

Using NIST CSF Tiers:

| Tier | Description | Current Organization |
|---|---|---|
| Tier 1 — Partial | Ad hoc, reactive, limited awareness | ✅ This organization |
| Tier 2 — Risk Informed | Some risk management practices | Target: 6 months |
| Tier 3 — Repeatable | Formally approved, consistently applied | Target: 18 months |
| Tier 4 — Adaptive | Continuously improved, threat-informed | Long-term goal |

---

*See `remediation-roadmap.md` for prioritized action steps with timelines.*
