# Access Control Policy

**Policy Number:** SEC-ACP-001
**Version:** 1.0
**Framework:** NIST CSF PR.AA | CIS Controls v8 — Control 5 & 6
**Effective Date:** 2025-Q4
**Owner:** Security Officer

---

## 1. Purpose

This policy establishes requirements for managing user access to organizational systems, applications, and data. It enforces the principles of least privilege, need-to-know, and separation of duties to reduce the risk of unauthorized access.

---

## 2. Principles

| Principle | Definition |
|---|---|
| **Least Privilege** | Users receive only the minimum access required for their job function |
| **Need-to-Know** | Access to sensitive data limited to those with a documented business need |
| **Separation of Duties** | No single user should control an entire critical process end-to-end |
| **Zero Trust** | No user or device is trusted by default; verification required for every access request |

---

## 3. Account Types and Standards

| Account Type | Description | Standards |
|---|---|---|
| Standard User | Day-to-day business tasks | No admin rights; MFA required for remote access |
| Privileged / Admin | System administration, security operations | Separate account from standard; MFA mandatory; access logged |
| Service Account | Used by applications and automated processes | No interactive login; rotate credentials every 90 days |
| Shared Account | Multiple users sharing one credential | **Prohibited** — each user must have a unique account |
| Guest Account | Temporary access for contractors or visitors | Time-limited; minimum permissions; revoked immediately after use |

---

## 4. Access Request and Provisioning

### 4.1 New Access Request Process

1. User or manager submits access request with business justification
2. Security Officer or IT Admin reviews request against least-privilege principle
3. Manager approval required for all access requests
4. Access provisioned within 2 business days of approval
5. Access request documented and retained for audit purposes

### 4.2 Privileged Access

- Privileged access requires additional written justification and approval from senior management
- Admin accounts must be separate from standard user accounts (e.g., `jsmith` for daily use, `jsmith-admin` for admin tasks)
- Privileged sessions must be logged and monitored
- Just-In-Time (JIT) access preferred — admin rights granted only when needed and revoked after task

---

## 5. Password and Authentication Requirements

| Requirement | Standard |
|---|---|
| Minimum password length | 12 characters |
| Complexity | Uppercase + lowercase + number + special character |
| Password history | Cannot reuse last 12 passwords |
| Maximum password age | 90 days for standard accounts |
| Maximum password age | 30 days for privileged accounts |
| Account lockout threshold | 5 failed attempts |
| Account lockout duration | 30 minutes (or until admin reset) |
| MFA requirement | Required for all remote access and all privileged accounts |
| Shared/default passwords | Strictly prohibited |

---

## 6. Access Review

| Review Type | Frequency | Scope |
|---|---|---|
| Privileged account review | Quarterly | All admin and service accounts |
| General user access review | Semi-annual | All active user accounts |
| Terminated employee review | Immediate | All accounts upon termination |
| Dormant account review | Monthly | Accounts inactive for 60+ days |

### 6.1 Access Certification Process

During each review period:
- Managers certify that each direct report's access is still appropriate
- Any access no longer needed must be revoked within 5 business days
- Findings documented and retained for 12 months

---

## 7. Access Revocation

| Trigger | Action | Timeline |
|---|---|---|
| Employee termination | Disable all accounts, revoke all access | Same day as termination |
| Role change | Revoke access from previous role | Within 24 hours of change |
| Leave of absence | Disable account | Before leave begins |
| Security incident | Emergency disable | Immediately upon discovery |
| Contractor engagement end | Revoke all access | Day contract ends |

**Termination Checklist:**
- [ ] Disable Active Directory account
- [ ] Revoke M365 / cloud service access
- [ ] Invalidate all active sessions and tokens
- [ ] Recover company devices
- [ ] Transfer data ownership if needed
- [ ] Document completion with timestamp

---

## 8. Remote Access

- All remote access requires VPN and MFA
- Split tunneling must be disabled for corporate VPN
- Remote desktop (RDP) must not be directly exposed to the internet
- Personal/unmanaged devices must not access systems containing sensitive data without MDM enrollment

---

## 9. Third-Party and Vendor Access

- All vendor access requires a signed agreement and documented business justification
- Vendor accounts must be time-limited and tied to specific engagement
- Vendor sessions should be monitored where possible
- Vendor access must be reviewed and approved before each engagement
- VPN or jump server required for all vendor remote access

---

## 10. Monitoring and Audit

The following events must be logged and reviewed regularly:

| Event | Log Source | Review Frequency |
|---|---|---|
| Successful logins | Windows Event Log / SIEM | Weekly |
| Failed logins (5+ from same source) | Windows Event Log / SIEM | Daily |
| Privileged account usage | Windows Event Log 4672, 4673 | Daily |
| New account creation | Windows Event Log 4720 | Daily |
| Account deletion or disabling | Windows Event Log 4726 | Daily |
| Admin group changes | Windows Event Log 4728, 4732 | Daily |
| Remote access sessions | VPN logs | Weekly |

---

## 11. Violations

Access control violations include:
- Sharing credentials with another user
- Accessing systems or data beyond assigned permissions
- Attempting to escalate privileges without authorization
- Using a colleague's credentials to access systems

Violations are subject to disciplinary action up to and including termination.

---

**Document Owner:** Security Officer
**Next Review:** 2026-Q4
