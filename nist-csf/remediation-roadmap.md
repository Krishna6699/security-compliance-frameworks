# NIST CSF 2.0 — Remediation Roadmap

**Organization:** Yayas Elite Cleaners (Simulated)
**Date:** 2025-Q4
**Owner:** Rama Krishna Jujjuri, Cybersecurity Analyst
**Goal:** Advance from NIST CSF Tier 1 (Partial) to Tier 2 (Risk Informed) within 6 months

---

## Prioritization Methodology

Items are prioritized using a **Risk Score = Impact × Likelihood** matrix:

| Score | Rating | Action Timeline |
|---|---|---|
| 9 | Critical | Immediate — within 30 days |
| 6–8 | High | Short-term — within 90 days |
| 3–5 | Medium | Mid-term — within 180 days |
| 1–2 | Low | Long-term — within 12 months |

---

## Phase 1 — Immediate Actions (0–30 Days)

### 1.1 Enable MFA on All Critical Accounts
- **Risk Score:** 9 (Critical)
- **NIST Control:** PR.AA-03
- **CIS Control:** CIS v8 Control 6.3
- **Action:**
  - Enable MFA on all email accounts (Google Workspace / Microsoft 365)
  - Enable MFA on all remote access (VPN, RDP)
  - Enable MFA on admin/privileged accounts first
- **Tool:** Microsoft Authenticator / Google Authenticator (free)
- **Effort:** 2–4 hours
- **Owner:** IT Administrator

---

### 1.2 Document Critical Asset Inventory
- **Risk Score:** 9 (Critical)
- **NIST Control:** ID.AM-01, ID.AM-02
- **Action:**
  - List all workstations, servers, network devices
  - List all software applications and cloud services
  - Identify which assets store or process customer PII
- **Tool:** Excel or free CMDB tool (Snipe-IT)
- **Effort:** 4–8 hours
- **Owner:** IT Administrator

---

### 1.3 Implement Automated Cloud Backups
- **Risk Score:** 9 (Critical)
- **NIST Control:** RC.RP-01
- **Action:**
  - Configure automated daily backups for all critical data
  - Store backups in a separate location (cloud + offline)
  - Test restoration of one backup within 30 days
- **Tool:** Backblaze Business ($7/month) or Azure Backup
- **Effort:** 3–5 hours
- **Owner:** IT Administrator

---

### 1.4 Create an Incident Response Contact List
- **Risk Score:** 9 (Critical)
- **NIST Control:** RS.CO-02, RS.MA-02
- **Action:**
  - Document who to call during a security incident
  - Include: IT support, legal, insurance, law enforcement contacts
  - Post physically and digitally
- **Effort:** 1 hour
- **Owner:** Business Owner

---

## Phase 2 — Short-Term Actions (30–90 Days)

### 2.1 Deploy Endpoint Detection & Response (EDR)
- **Risk Score:** 8 (High)
- **NIST Control:** DE.CM-09, PR.AA-01
- **Action:**
  - Replace basic AV with EDR solution on all endpoints
  - Configure alerts for suspicious process execution
- **Tool:** Microsoft Defender for Business (~$3/user/month) or Malwarebytes EDR
- **Effort:** 4–8 hours deployment

---

### 2.2 Implement Centralized Log Collection
- **Risk Score:** 8 (High)
- **NIST Control:** DE.AE-03, DE.CM-01
- **Action:**
  - Forward Windows Event Logs to central log collector
  - Enable audit logging: login events, privilege use, file access
  - Retain logs for minimum 90 days
- **Tool:** Microsoft Sentinel (free tier) or Wazuh (open source)
- **Effort:** 8–16 hours

---

### 2.3 Conduct Security Awareness Training
- **Risk Score:** 7 (High)
- **NIST Control:** PR.AT-01
- **Action:**
  - Deliver phishing awareness training to all staff
  - Run one simulated phishing test
  - Document completion
- **Tool:** KnowBe4 free trial or Proofpoint Security Awareness (free tier)
- **Effort:** 2–4 hours to set up

---

### 2.4 Establish Patch Management Process
- **Risk Score:** 7 (High)
- **NIST Control:** PR.IP-01
- **Action:**
  - Enable automatic OS updates on all endpoints
  - Create a monthly patch review checklist
  - Document software versions and patch status
- **Effort:** 2 hours setup, 1 hour monthly

---

### 2.5 Write a Basic Incident Response Plan
- **Risk Score:** 9 (Critical — delayed from Phase 1 due to effort)
- **NIST Control:** RS.MA-01, RS.MI-01
- **Action:** Use the template in `../policies/incident-response-plan.md`
- **Effort:** 4–6 hours

---

## Phase 3 — Mid-Term Actions (90–180 Days)

### 3.1 Implement Data Classification Policy
- **Risk Score:** 6
- **NIST Control:** ID.AM-05
- **Action:**
  - Label all data: Public / Internal / Confidential / Restricted
  - Apply handling rules per classification
  - See `../policies/access-control-policy.md`

### 3.2 Formal Risk Assessment
- **Risk Score:** 6
- **NIST Control:** GV.RM-01, ID.RA-01
- **Action:**
  - Identify top 10 risks to the organization
  - Score each by likelihood and impact
  - Document treatment: Accept / Mitigate / Transfer / Avoid

### 3.3 Vendor Security Review
- **Risk Score:** 5
- **NIST Control:** GV.SC-01
- **Action:**
  - List all third-party vendors with system access
  - Request SOC 2 reports or security questionnaire responses
  - Add security requirements to new vendor contracts

### 3.4 Tabletop Exercise — Ransomware Scenario
- **Risk Score:** 6
- **NIST Control:** RC.RP-05, RS.MA-01
- **Action:**
  - Conduct a 2-hour tabletop exercise simulating ransomware attack
  - Participants: IT, management, key staff
  - Document lessons learned and update IR plan

---

## Roadmap Summary

```
Month 1:  MFA ✓ | Asset Inventory ✓ | Backups ✓ | IR Contacts ✓
Month 2:  EDR ✓ | Log Collection ✓ | Awareness Training ✓
Month 3:  Patch Management ✓ | Incident Response Plan ✓
Month 4:  Data Classification ✓ | Risk Assessment ✓
Month 5:  Vendor Review ✓
Month 6:  Tabletop Exercise ✓ | NIST CSF Re-Assessment
```

**Expected maturity after 6 months:** NIST CSF Tier 2 (Risk Informed)
**Expected control coverage improvement:** 22% → 65%+

---

*Assessment baseline: `assessment-template.md`*
*Gap details: `gap-analysis.md`*
