# Incident Response Plan

**Policy Number:** SEC-IRP-001
**Version:** 1.0
**Framework:** NIST SP 800-61 Rev. 2
**Effective Date:** 2025-Q4
**Owner:** Security Officer

---

## 1. Purpose

This Incident Response Plan (IRP) establishes procedures for detecting, responding to, and recovering from cybersecurity incidents. It is aligned with NIST SP 800-61 Rev. 2 and covers the four phases of incident response: Preparation, Detection & Analysis, Containment/Eradication/Recovery, and Post-Incident Activity.

---

## 2. Incident Classification

| Severity | Definition | Response Time | Examples |
|---|---|---|---|
| **P1 — Critical** | Active breach; data exfiltration or ransomware in progress | Immediate (< 1 hour) | Ransomware, active data theft, system compromise |
| **P2 — High** | Confirmed incident; no active exfiltration | < 4 hours | Malware detected, unauthorized admin access |
| **P3 — Medium** | Suspected incident or policy violation | < 24 hours | Phishing click, suspicious login, AV alert |
| **P4 — Low** | Anomaly requiring investigation | < 72 hours | Failed logins, unusual network traffic |

---

## 3. Incident Response Team

| Role | Responsibility | Contact |
|---|---|---|
| Incident Commander | Overall coordination and decisions | Security Officer |
| Security Analyst | Technical investigation and containment | IT Security Lead |
| IT Administrator | System access, isolation, recovery | IT Admin |
| Legal / Compliance | Regulatory notification, documentation | Legal Counsel |
| Communications Lead | Internal and external communications | Management |

---

## 4. Phase 1 — Preparation

### 4.1 Tools and Resources to Have Ready

- [ ] Incident tracking system (ServiceNow / Jira / spreadsheet)
- [ ] Network diagrams and asset inventory
- [ ] Contact list for all IR team members (printed + digital)
- [ ] Forensic imaging tools (FTK Imager, dd)
- [ ] Isolated network segment or VLAN for quarantine
- [ ] Out-of-band communication method (personal phones if email is compromised)
- [ ] Legal and cyber insurance contact numbers
- [ ] CISA emergency contact: 1-888-282-0870

### 4.2 Exercises

- Tabletop exercise conducted: **annually**
- Last exercise date: _______________
- Next exercise date: _______________

---

## 5. Phase 2 — Detection and Analysis

### 5.1 Detection Sources

| Source | What It Detects |
|---|---|
| SIEM alerts | Failed logins, suspicious processes, lateral movement |
| EDR alerts | Malware execution, credential dumping, persistence |
| User reports | Phishing emails, strange system behavior |
| Help desk tickets | Account lockouts, performance issues |
| Third-party notification | Threat intel, vendor alerts, law enforcement |

### 5.2 Initial Triage Checklist

When an alert or report is received:

- [ ] Record date, time, and source of detection
- [ ] Identify affected systems, users, and data
- [ ] Assign an initial severity level (P1–P4)
- [ ] Open an incident ticket with unique ID
- [ ] Notify Incident Commander immediately for P1/P2
- [ ] Preserve logs — do not reboot affected systems
- [ ] Begin timeline documentation

### 5.3 Indicators of Compromise (IOCs) to Look For

| Category | Examples |
|---|---|
| Network | Unusual outbound traffic, connections to known-bad IPs, DNS anomalies |
| Authentication | Failed logins, impossible travel, off-hours access, new admin accounts |
| Endpoint | New scheduled tasks, unusual processes, disabled AV, registry changes |
| Email | Phishing links clicked, unusual forwarding rules, executive impersonation |
| Data | Large file transfers, mass file access, cloud uploads to unknown destinations |

---

## 6. Phase 3 — Containment, Eradication, and Recovery

### 6.1 Containment Strategies

| Scenario | Containment Action |
|---|---|
| Compromised endpoint | Isolate from network (disable NIC or move to quarantine VLAN) |
| Compromised account | Disable account, reset credentials, revoke tokens |
| Ransomware | Immediately isolate affected systems; do NOT pay ransom without legal consultation |
| Phishing email | Pull email from all mailboxes; block sender domain |
| Data exfiltration | Block destination IPs/domains at firewall; engage legal |

### 6.2 Evidence Preservation

Before any remediation:
- [ ] Take forensic image of affected system disk
- [ ] Export and preserve all relevant logs
- [ ] Document all actions with timestamps
- [ ] Photograph physical evidence if applicable
- [ ] Maintain chain of custody documentation

### 6.3 Eradication Checklist

- [ ] Identify root cause of incident
- [ ] Remove malware, backdoors, or unauthorized access
- [ ] Patch exploited vulnerability
- [ ] Reset all potentially compromised credentials
- [ ] Audit all privileged accounts for unauthorized changes
- [ ] Verify no persistence mechanisms remain

### 6.4 Recovery Checklist

- [ ] Restore systems from clean backups (verify backup integrity first)
- [ ] Re-image compromised endpoints if necessary
- [ ] Gradually restore systems to production with monitoring
- [ ] Verify normal operations before closing incident
- [ ] Monitor restored systems closely for 30 days

---

## 7. Playbooks

### 7.1 Ransomware Playbook

1. **Detect** — Unusual file encryption activity, ransom note files, EDR alert
2. **Contain** — Immediately isolate ALL affected systems from network
3. **Assess** — Identify scope: which systems, what data, when started
4. **Preserve** — Do not reboot; capture forensic image first
5. **Notify** — Incident Commander, legal, cyber insurance, law enforcement (FBI IC3)
6. **Recover** — Restore from last known-good backup after full eradication
7. **Report** — CISA ransomware reporting: ransomware.cisa.gov

### 7.2 Phishing Incident Playbook

1. **Detect** — User reports suspicious email or EDR flags credential harvest
2. **Analyze** — Examine email headers, links, attachments in sandbox
3. **Contain** — Remove email from all mailboxes; block sender/domain at email gateway
4. **Assess** — Determine if any user clicked link or submitted credentials
5. **Reset** — Force password reset for all users who interacted with email
6. **Train** — Send awareness reminder to all staff post-incident

### 7.3 Unauthorized Access Playbook

1. **Detect** — SIEM alert for impossible travel, new admin account, off-hours access
2. **Verify** — Confirm with user whether activity is legitimate
3. **Contain** — Disable account immediately if unauthorized
4. **Investigate** — Review all activity from compromised account for past 30 days
5. **Eradicate** — Remove any persistence mechanisms created by attacker
6. **Recover** — Re-enable account after full credential reset and MFA verification

---

## 8. Phase 4 — Post-Incident Activity

### 8.1 Post-Incident Review (Within 2 Weeks)

Conduct a lessons-learned meeting covering:
- What happened and when?
- How was it detected?
- How effective was the response?
- What would have prevented the incident?
- What process improvements are needed?

### 8.2 Documentation Requirements

Each incident must be documented with:
- [ ] Incident ID and severity
- [ ] Timeline of events
- [ ] Systems and data affected
- [ ] Actions taken with timestamps
- [ ] Root cause analysis
- [ ] Lessons learned
- [ ] Remediation actions completed

### 8.3 Regulatory Notification Requirements

| Regulation | Trigger | Timeline |
|---|---|---|
| HIPAA | PHI breach affecting any number of individuals | 60 days to HHS OCR; 60 days to affected individuals |
| State breach law (CT) | PII breach affecting CT residents | Expedient notice; no later than 90 days |
| PCI DSS | Payment card data compromised | Immediately notify card brands and acquiring bank |

---

## 9. Plan Maintenance

This plan must be reviewed and updated:
- Annually
- After every P1 or P2 incident
- After significant changes to IT infrastructure
- After tabletop exercise findings

**Last Review:** 2025-Q4
**Next Review:** 2026-Q4
