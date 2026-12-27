# Enterprise IAM Security Assessment

A hands-on Identity and Access Management (IAM) security assessment portfolio project executed on a Windows 11 virtual machine (`DESKTOP-3IS4127`) in VMware Workstation. The lab covers local account and group provisioning, Access Control Matrix (ACM) baselining, least-privilege auditing, User Access Review (UAR), leaver offboarding remediation, post-remediation verification, and audit-ready black-and-white reporting.

## Environment & Scope
- **Target Host:** Windows 11 VM (`DESKTOP-3IS4127`, VMware Workstation)
- **Assessment Date:** December 27, 2026
- **Accounts Audited (6):** `amali.finance`, `kasun.finance`, `nuwan.it`, `dilini.cs`, `sahan.audit`, `kavindu.left`
- **Groups Audited (5):** `Administrators`, `Finance_Team`, `IT_Support`, `Customer_Service`, `Audit_Compliance`
- **Verification Scope:** OS-level PowerShell verification (`Get-LocalUser` and `Get-LocalGroupMember`) completed and documented; optional GUI/switch-user UAT out of scope.

## Key Findings & Remediation Summary

| ID | Account | Severity | Violation Identified | Remediation Applied | Post-Remediation State |
| :--- | :--- | :--- | :--- | :--- | :--- |
| IAM-001 | `nuwan.it` | Critical | Standing local `Administrators` membership alongside `IT_Support` | Removed from `Administrators`; retained `IT_Support` | Compliant (`Enabled: True`) |
| IAM-002 | `kavindu.left` | Critical | Lingering active leaver account (`Enabled: True`) in `Customer_Service` | Disabled account; removed from `Customer_Service` | Disabled (`Enabled: False`, no groups) |
| IAM-003 | `dilini.cs` | High | Unauthorized cross-departmental membership in `Finance_Team` | Removed from `Finance_Team`; retained `Customer_Service` | Compliant (`Enabled: True`) |

## Tasks Completed (1-9)
1. **Windows Lab Environment Setup:** Initialized an elevated Administrator PowerShell session on `DESKTOP-3IS4127`.
2. **User Accounts, Groups & Inventory Export:** Provisioned the 6 lab users and 5 groups, then exported group membership data to CSV.
3. **Access Control Matrix (ACM) Baselining:** Mapped expected departmental roles against authorized group entitlements.
4. **User Account Status Check:** Audited local account enabled states, metadata, and descriptions.
5. **Excessive Permissions Identification:** Enumerated direct memberships across privileged and departmental security groups.
6. **Least Privilege Principle Audit:** Cross-referenced each account against all 5 groups and flagged policy violations.
7. **User Access Review (UAR):** Documented formal review dispositions, risk ratings, and remediation actions.
8. **Leaver Deactivation, Remediation & Verification:** Executed PowerShell offboarding/revocation commands and verified clean post-remediation state.
9. **Findings & Remediation Documentation:** Consolidated all commands, task-aligned screenshots, outputs, and recommendations into a black-and-white report.

## Repository Structure

```text
02-IAM-Security-Assessment/
├── README.md
├── Lab-Setup/
│   ├── 01-PowerShell-Admin-Ready.png
│   ├── 02-Users-Groups-Part1.png
│   ├── 02-Users-Groups-Part2.png
│   └── 03-Export-Group-Members.png
├── Access-Matrix/
│   ├── IAM_Group_Members.csv
│   └── Access_Control_Matrix.csv
├── Findings/
│   ├── 04-Local-Users-Status.png
│   ├── 05-Excessive-Permissions-Check.png
│   ├── 06-Least-Privilege-Audit.png
│   ├── User_Access_Review.md
│   ├── 08-Leaver-Deactivation.png
│   └── 08-Post-Remediation-Verify.png
└── Final-Report/
    ├── Enterprise_IAM_Security_Assessment_Report.pdf
    └── Enterprise_IAM_Security_Assessment_Report.docx
