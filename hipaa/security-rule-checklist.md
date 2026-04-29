# HIPAA Security Rule — Compliance Checklist

**Purpose:** Evaluate administrative, physical, and technical safeguard compliance with the HIPAA Security Rule (45 CFR Part 164)
**Scope:** Any organization handling Protected Health Information (PHI)
**Last Updated:** 2025-Q4

---

## How to Use This Checklist

Rate each safeguard:
- ✅ **Compliant** — Fully implemented and documented
- ⚠️ **Partial** — In place but incomplete or not consistently applied
- ❌ **Non-Compliant** — Not implemented
- 🔵 **N/A** — Not applicable

---

## Part 1 — Administrative Safeguards (§164.308)

### 1.1 Security Management Process

| Requirement | Status | Notes |
|---|---|---|
| Risk analysis conducted and documented | ❌ | Must be performed and kept on file |
| Risk management plan implemented | ❌ | Remediation roadmap required |
| Sanctions policy for workforce violations | ⚠️ | Informal; must be formalized |
| Information system activity review (log review) | ❌ | No SIEM or log review process |

### 1.2 Assigned Security Responsibility

| Requirement | Status | Notes |
|---|---|---|
| Security Officer designated | ⚠️ | Owner performs this role informally |
| Security Officer responsibilities documented | ❌ | Not formally defined |

### 1.3 Workforce Security

| Requirement | Status | Notes |
|---|---|---|
| Access authorization procedures in place | ⚠️ | Informal; not documented |
| Workforce clearance procedure | ❌ | No background check process |
| Termination procedures include access revocation | ⚠️ | Done informally; no checklist |

### 1.4 Information Access Management

| Requirement | Status | Notes |
|---|---|---|
| Policies for access to PHI are documented | ❌ | No formal access policy |
| Access authorization is role-based | ❌ | All staff have broad access |
| Access modification procedures exist | ⚠️ | Ad hoc only |

### 1.5 Security Awareness and Training

| Requirement | Status | Notes |
|---|---|---|
| Security reminders provided to workforce | ❌ | No training program |
| Protection from malicious software training | ❌ | No phishing awareness |
| Login monitoring training provided | ❌ | Staff unaware of login procedures |
| Password management training provided | ❌ | No password policy enforced |

### 1.6 Security Incident Procedures

| Requirement | Status | Notes |
|---|---|---|
| Incident response policies and procedures documented | ❌ | No IR plan |
| Security incidents identified and reported | ❌ | No reporting mechanism |
| Incident response and mitigation documented | ❌ | No documentation process |

### 1.7 Contingency Plan

| Requirement | Status | Notes |
|---|---|---|
| Data backup plan established | ⚠️ | Inconsistent manual backups |
| Disaster recovery plan documented | ❌ | No DRP |
| Emergency mode operations plan exists | ❌ | No plan |
| Testing and revision procedures exist | ❌ | Never tested |
| Applications and data criticality analysis | ❌ | Not performed |

### 1.8 Evaluation

| Requirement | Status | Notes |
|---|---|---|
| Periodic technical and non-technical evaluation | ❌ | No formal evaluation cycle |

---

## Part 2 — Physical Safeguards (§164.310)

### 2.1 Facility Access Controls

| Requirement | Status | Notes |
|---|---|---|
| Contingency operations procedures exist | ❌ | None documented |
| Facility security plan documented | ❌ | None |
| Access control and validation procedures | ⚠️ | Basic door locks only |
| Maintenance records for physical components | ❌ | No records kept |

### 2.2 Workstation Use

| Requirement | Status | Notes |
|---|---|---|
| Workstation use policies documented | ❌ | No acceptable use policy |
| PHI access limited to authorized workstations | ❌ | PHI accessible from all machines |

### 2.3 Workstation Security

| Requirement | Status | Notes |
|---|---|---|
| Physical safeguards for workstations with PHI | ⚠️ | Locked office; no screen locks |
| Screen lock / session timeout configured | ❌ | Not configured |

### 2.4 Device and Media Controls

| Requirement | Status | Notes |
|---|---|---|
| Disposal procedures for PHI media | ❌ | Old drives not securely wiped |
| Media re-use procedures documented | ❌ | No procedure |
| Accountability for hardware and media movement | ❌ | No tracking |
| Data backup before equipment movement | ⚠️ | Sometimes done informally |

---

## Part 3 — Technical Safeguards (§164.312)

### 3.1 Access Control

| Requirement | Status | Notes |
|---|---|---|
| Unique user identification for all users | ⚠️ | Shared accounts in use |
| Emergency access procedure documented | ❌ | None |
| Automatic logoff configured | ❌ | No session timeout |
| Encryption and decryption of PHI | ⚠️ | HTTPS in use; at-rest encryption inconsistent |

### 3.2 Audit Controls

| Requirement | Status | Notes |
|---|---|---|
| Hardware and software activity audit logs | ❌ | No centralized logging |
| Audit log review process established | ❌ | No review process |
| Log retention policy defined | ❌ | Logs not retained |

### 3.3 Integrity Controls

| Requirement | Status | Notes |
|---|---|---|
| PHI is not improperly altered or destroyed | ⚠️ | No integrity controls in place |
| Electronic mechanisms to confirm PHI integrity | ❌ | Not implemented |

### 3.4 Person or Entity Authentication

| Requirement | Status | Notes |
|---|---|---|
| Identity verified before granting PHI access | ⚠️ | Password only; no MFA |
| MFA implemented for remote PHI access | ❌ | Not implemented |

### 3.5 Transmission Security

| Requirement | Status | Notes |
|---|---|---|
| Encryption used for PHI in transit | ✅ | HTTPS/TLS in use |
| Integrity controls for transmitted PHI | ⚠️ | HTTPS covers basic integrity |

---

## Compliance Summary

| Safeguard Category | Total Controls | Compliant | Partial | Non-Compliant |
|---|---|---|---|---|
| Administrative | 24 | 0 | 7 | 17 |
| Physical | 12 | 0 | 3 | 9 |
| Technical | 13 | 1 | 4 | 8 |
| **Total** | **49** | **1** | **14** | **34** |

**Overall Compliance Rate: 31% (including partials)**

---

## Top 5 Critical HIPAA Gaps

1. **No risk analysis** — HIPAA requires a documented risk analysis as a foundation for all other safeguards
2. **No incident response plan** — Required by §164.308(a)(6)
3. **Shared user accounts** — Violates unique user identification requirement (§164.312(a)(2)(i))
4. **No audit logging** — Required by §164.312(b); zero log visibility into PHI access
5. **No MFA on remote access** — PHI accessible over the internet with password only

---

## Recommended Immediate Actions

1. Perform and document a HIPAA risk analysis (use NIST SP 800-30 methodology)
2. Eliminate all shared accounts — assign unique credentials per user
3. Enable MFA on all systems with PHI access
4. Enable and centralize audit logging
5. Draft and distribute an Incident Response Plan

---

*See `phi-data-handling-policy.md` for PHI classification and handling procedures.*
*See `../policies/incident-response-plan.md` for IR plan template.*
