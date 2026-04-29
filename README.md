# security-compliance-frameworks

A practical reference repository covering security compliance frameworks, risk assessments, and policy templates used in real-world security operations. Built to support SOC analysts, GRC practitioners, and security administrators working in regulated environments.

---

## Author

**Rama Krishna Jujjuri**
M.S. Cybersecurity & Networks — University of New Haven (2025)
CompTIA Security+ | SC-200 (In Progress)
[LinkedIn](https://linkedin.com/in/rama-krishna-jujjuri) | [GitHub](https://github.com/Krishna6699)

---

## Repository Structure

```
security-compliance-frameworks/
├── nist-csf/
│   ├── assessment-template.md       # NIST CSF 2.0 assessment for a small business
│   ├── gap-analysis.md              # Current vs target state gap analysis
│   └── remediation-roadmap.md       # Prioritized remediation plan with timelines
├── hipaa/
│   ├── security-rule-checklist.md   # HIPAA Security Rule administrative/technical controls
│   └── phi-data-handling-policy.md  # PHI data classification and handling procedures
├── policies/
│   ├── acceptable-use-policy.md     # AUP for organizational IT resources
│   ├── incident-response-plan.md    # IR plan aligned with NIST SP 800-61
│   ├── password-policy.md           # Password and authentication standards
│   └── access-control-policy.md    # IAM and least-privilege access policy
└── README.md
```

---

## Frameworks Covered

| Framework | Folder | Use Case |
|---|---|---|
| NIST CSF 2.0 | `nist-csf/` | Enterprise security posture assessment |
| NIST SP 800-61 | `policies/` | Incident response planning |
| HIPAA Security Rule | `hipaa/` | Healthcare data protection |
| CIS Controls v8 | `policies/` | Security policy baselines |

---

## MITRE ATT&CK Alignment

| Document | Relevant Tactics |
|---|---|
| `incident-response-plan.md` | Detection, Response, Recovery |
| `access-control-policy.md` | Credential Access (T1078), Privilege Escalation (T1548) |
| `hipaa/security-rule-checklist.md` | Initial Access, Exfiltration |
| `nist-csf/gap-analysis.md` | All tactics — framework-level coverage |

---

## Related Projects

- [security-scripts](https://github.com/Krishna6699/security-scripts) — Python, PowerShell & Bash security tooling
- [soc-sentinel-home-lab](https://github.com/Krishna6699/soc-sentinel-home-lab) — Microsoft Sentinel SIEM lab
- [kql-detection-library](https://github.com/Krishna6699/kql-detection-library) — KQL detection rules mapped to MITRE ATT&CK
