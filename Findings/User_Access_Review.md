# User Access Review (UAR) — Enterprise IAM Security Assessment

- **Environment:** Windows 11 VM (`DESKTOP-3IS4127`, VMware)
- **Review Date:** 2026-12-27
- **Scope:** Local Users & Groups (`Administrators`, `Finance_Team`, `IT_Support`, `Customer_Service`, `Audit_Compliance`)

## Executive Summary

A local IAM audit identified **3 policy violations** out of 6 reviewed accounts:
- **Critical (2):** Excessive local administrator access (`nuwan.it`) and an active leaver account (`kavindu.left`).
- **High (1):** Unauthorized cross-department group membership (`dilini.cs`).

## Review Findings

| User | Role / Description | Assigned Groups | Account Enabled | Status | Risk | Remediation Action |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `amali.finance` | Finance Officer | `Finance_Team` | True | Compliant | Low | Retain access |
| `kasun.finance` | Finance Manager | `Finance_Team` | True | Compliant | Low | Retain access |
| `sahan.audit` | Internal Auditor | `Audit_Compliance` | True | Compliant | Low | Retain access |
| `nuwan.it` | IT Support Engineer | `IT_Support`, `Administrators` | True | Violation | Critical | Remove from `Administrators`; enforce JIT/PAM |
| `dilini.cs` | Customer Service Rep | `Customer_Service`, `Finance_Team` | True | Violation | High | Remove from `Finance_Team`; confirm ticket approval |
| `kavindu.left` | Former Employee - Resigned | `Customer_Service` | True | Violation | Critical | Disable account and remove from `Customer_Service` |

## Evidence References

- `Findings/04-Local-Users-Status.png` — Local account enabled/disabled state
- `Findings/05-Excessive-Permissions-Check.png` — Group membership verification
- `Findings/06-Least-Privilege-Audit.png` — Automated least-privilege audit summary
- `Access-Matrix/IAM_Group_Members.csv` — Exported group inventory
- `Access-Matrix/Access_Control_Matrix.csv` — Expected vs. actual access baseline