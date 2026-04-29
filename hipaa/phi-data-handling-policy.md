# PHI Data Classification and Handling Policy

**Policy Number:** SEC-HIPAA-001
**Version:** 1.0
**Effective Date:** 2025-Q4
**Owner:** Security Officer
**Review Cycle:** Annual

---

## 1. Purpose

This policy establishes requirements for the classification, handling, storage, transmission, and disposal of Protected Health Information (PHI) in compliance with the HIPAA Security Rule (45 CFR Part 164) and Privacy Rule (45 CFR Part 160 and 164).

---

## 2. Scope

This policy applies to all workforce members, contractors, and third-party vendors who create, receive, maintain, or transmit PHI on behalf of the organization.

---

## 3. Definition of PHI

Protected Health Information includes any individually identifiable health information transmitted or maintained in any form, including:

| PHI Identifier | Examples |
|---|---|
| Names | Patient first and last name |
| Geographic data | Address, ZIP code, dates |
| Dates | Birth date, admission date, discharge date |
| Phone numbers | Mobile, home, work |
| Email addresses | Personal or work email |
| Social Security Numbers | Full or partial SSN |
| Medical record numbers | Patient ID, account number |
| Health plan numbers | Insurance member ID |
| Device identifiers | Serial numbers of implanted devices |
| IP addresses | If linked to an individual |
| Biometric identifiers | Fingerprints, voice prints |
| Photographs | Full face or comparable image |

---

## 4. Data Classification Tiers

| Classification | Description | Examples |
|---|---|---|
| **Restricted** | PHI — highest sensitivity; regulatory requirements apply | Patient records, diagnosis, treatment info |
| **Confidential** | Internal sensitive business data; no regulatory requirement | Financial records, HR data, contracts |
| **Internal** | Non-public operational data | Internal memos, process documents |
| **Public** | Approved for public release | Marketing materials, public website |

---

## 5. PHI Handling Requirements

### 5.1 Access Controls

- PHI must only be accessed by workforce members with a legitimate business need
- Access must be granted on a **least-privilege basis** — minimum necessary standard applies
- All PHI access must use **unique user credentials** — shared accounts are prohibited
- **Multi-factor authentication (MFA)** is required for all systems containing PHI
- Remote access to PHI requires VPN + MFA at minimum

### 5.2 Storage Requirements

| Storage Type | Requirement |
|---|---|
| Local workstation | Encryption required (BitLocker / FileVault) |
| Cloud storage | Encryption at rest required; HIPAA BAA must be in place |
| Portable media (USB, external drives) | Encryption required; PHI storage on unencrypted USB is prohibited |
| Email attachments | PHI must not be sent via unencrypted email |
| Paper records | Stored in locked cabinets; access logged |

### 5.3 Transmission Requirements

- PHI transmitted electronically must use **TLS 1.2 or higher**
- PHI must **never** be transmitted via unencrypted email, SMS, or messaging apps
- File transfers must use SFTP or encrypted file sharing platforms with a signed BAA
- PHI must not be transmitted to personal email addresses

### 5.4 Display and Screen Controls

- Workstations displaying PHI must have **screen locks** activating after 5 minutes of inactivity
- PHI must not be displayed in public areas where unauthorized individuals could view it
- Printer output containing PHI must be retrieved immediately and not left unattended

---

## 6. PHI Retention and Disposal

### 6.1 Retention Schedule

| PHI Type | Retention Period |
|---|---|
| Medical records (adults) | 6 years from date of creation or last use |
| Medical records (minors) | Until patient turns 21 or 6 years — whichever is longer |
| Billing records | 7 years |
| Email containing PHI | 6 years |

### 6.2 Secure Disposal

| Media Type | Disposal Method |
|---|---|
| Hard drives / SSDs | DoD 5220.22-M wipe or physical destruction |
| USB / portable media | Physical destruction or certified wipe |
| Paper records | Cross-cut shredding (DIN 66399 Level P-4 minimum) |
| Mobile devices | Factory reset + encryption verification before disposal |
| Cloud data | Verified deletion with provider confirmation |

---

## 7. Business Associate Agreements (BAA)

- A signed BAA is required before sharing PHI with any third-party vendor or service provider
- BAAs must be reviewed and renewed annually
- Vendors without a valid BAA must not receive PHI under any circumstances
- A log of all active BAAs must be maintained by the Security Officer

---

## 8. Breach Notification Requirements

In the event of a PHI breach, the following notification timelines apply:

| Notification Target | Timeline |
|---|---|
| Affected individuals | Within 60 days of discovery |
| HHS Office for Civil Rights | Within 60 days (breaches affecting 500+ individuals: immediate) |
| Media (if 500+ in a state affected) | Within 60 days |

A breach is defined as impermissible use or disclosure of PHI that compromises its security or privacy, unless the organization can demonstrate a low probability of compromise based on a four-factor risk assessment.

---

## 9. Sanctions

Violations of this policy will result in sanctions up to and including termination of employment or contract, and may result in civil or criminal penalties under HIPAA.

| Violation Severity | Example | Sanction |
|---|---|---|
| Minor / Unintentional | Accidentally emailing PHI internally | Retraining |
| Moderate | Sending PHI to wrong patient | Written warning + retraining |
| Serious | Accessing PHI without authorization | Suspension or termination |
| Willful neglect | Knowingly selling PHI | Termination + law enforcement referral |

---

## 10. Policy Review

This policy shall be reviewed annually or following any:
- HIPAA regulatory update
- Significant organizational change
- Security incident involving PHI
- New technology deployment affecting PHI

---

**Document Owner:** Security Officer
**Approved By:** Senior Management
**Next Review Date:** 2026-Q4
