# Password and Authentication Policy

**Policy Number:** SEC-PWD-001
**Version:** 1.0
**Framework:** NIST SP 800-63B | CIS Controls v8 — Control 5
**Effective Date:** 2025-Q4
**Owner:** Security Officer

---

## 1. Purpose

This policy establishes minimum standards for password creation, management, and authentication to protect organizational systems and data from unauthorized access.

---

## 2. Password Requirements

### 2.1 Standard User Accounts

| Requirement | Standard |
|---|---|
| Minimum length | 12 characters |
| Complexity | At least one: uppercase, lowercase, number, special character |
| Maximum age | 90 days |
| Minimum age | 1 day (prevents immediate reuse cycling) |
| Password history | Cannot reuse last 12 passwords |
| Common password check | Must not match known-breached passwords |

### 2.2 Privileged and Admin Accounts

| Requirement | Standard |
|---|---|
| Minimum length | 16 characters |
| Complexity | Uppercase + lowercase + number + special character |
| Maximum age | 30 days |
| MFA | **Mandatory — no exceptions** |
| Session timeout | 15 minutes of inactivity |

### 2.3 Service Accounts

| Requirement | Standard |
|---|---|
| Minimum length | 20 characters |
| Complexity | Randomly generated |
| Rotation | Every 90 days or upon personnel change |
| Storage | Password vault only (e.g., CyberArk, Azure Key Vault) |
| Interactive login | Disabled |

---

## 3. Multi-Factor Authentication (MFA)

MFA is **required** for:
- All remote access (VPN, RDP, cloud portals)
- All privileged and admin accounts
- All email accounts
- All systems containing sensitive or regulated data (PHI, PII, financial)

**Acceptable MFA methods (in order of preference):**

| Method | Security Level | Notes |
|---|---|---|
| Hardware security key (FIDO2/WebAuthn) | Highest | YubiKey, Google Titan |
| Authenticator app (TOTP) | High | Microsoft Authenticator, Google Authenticator |
| Push notification | Medium | Microsoft Authenticator push |
| SMS one-time code | Low | Permitted only where no other option exists |
| Email one-time code | Low | Permitted only where no other option exists |

**SMS and email OTP are not recommended** due to SIM-swapping and email compromise risks. They are permitted only as a last resort.

---

## 4. Password Storage and Handling

| Rule | Requirement |
|---|---|
| Passwords in code | Strictly prohibited — use environment variables or secrets manager |
| Passwords in email | Strictly prohibited |
| Passwords in chat | Strictly prohibited |
| Written on paper | Strictly prohibited |
| Password manager use | Strongly recommended for all users |
| Sharing passwords | Strictly prohibited |

**Approved password managers:** Bitwarden, 1Password, LastPass Enterprise, Azure AD Password Protection

---

## 5. Account Lockout Policy

| Setting | Value |
|---|---|
| Failed login threshold | 5 consecutive failed attempts |
| Lockout duration | 30 minutes (auto-unlock) or administrator reset |
| Reset counter after | 30 minutes of no failed attempts |
| Privileged account lockout | Immediate — requires admin reset |

---

## 6. Default and Vendor Passwords

- All default passwords on devices, software, and services must be changed before deployment
- Vendor-supplied temporary passwords must be changed at first login
- Network devices (routers, switches, firewalls) must not retain factory default credentials
- Compliance with this requirement must be verified during system commissioning

---

## 7. Password Reset Procedures

### 7.1 Self-Service Reset

- Users may reset their own passwords through the approved self-service portal
- Identity must be verified via MFA before reset is permitted
- Password reset links expire after 60 minutes

### 7.2 Administrator-Assisted Reset

- Help desk may reset a password after verifying user identity via:
  - Employee ID + manager confirmation, or
  - Government-issued ID verification for high-privilege accounts
- Reset must be logged with timestamp and requestor identity

---

## 8. Monitoring and Alerting

The following events trigger automatic alerts to the security team:

| Event | Alert |
|---|---|
| 5+ failed logins within 10 minutes | Immediate alert — possible brute force |
| Password reset outside business hours | Alert for review |
| Admin account password change | Immediate notification to Security Officer |
| MFA disabled on any account | Immediate alert |
| Login from new geographic location | Alert to user and security team |

---

## 9. User Responsibilities

All users must:
- Create unique passwords — never reuse passwords across systems
- Never share their password with anyone, including IT staff
- Report suspected password compromise to the security team immediately
- Use the approved password manager for storing credentials
- Enable MFA on all applicable accounts

---

## 10. Violations

Violation of this policy may result in disciplinary action. Examples include:
- Sharing credentials with a colleague
- Writing passwords on paper in an unsecured location
- Using a personal password on a corporate system
- Disabling MFA without authorization

---

**Document Owner:** Security Officer
**Next Review:** 2026-Q4
