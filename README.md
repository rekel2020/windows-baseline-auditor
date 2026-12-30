# Windows Baseline Auditor

This PowerShell script checks ten key security settings on a Windows machine and shows you what needs fixing.

## Why I built it

During my internship, I used Local Group Policy and folder permissions to restrict a user account, and I designed access controls for a company with 35 users. I built this project to turn those ideas into a tool that checks if a machine meets a security baseline.

## What it checks

- Firewall status on all profiles
- Guest account
- Number of local administrators
- Minimum password length
- Account lockout
- Remote Desktop
- User Account Control
- SMB version 1
- Defender real-time protection
- Risky listening ports (FTP, Telnet, RDP, and VNC)

## How it works

1. Run `.\Audit-Baseline.ps1`.
2. For each check, it shows PASS or FAIL, explains why the setting matters, and suggests a fix.
3. It saves the results as CSV and HTML reports.

## Python analysis

A small Python script, `compare_audits.py`, reads two audit reports (before and after) on my PC and prints the before-and-after table below. PowerShell collects the data, and Python analyzes it.

## Testing

In Windows Sandbox, I deliberately made the machine less secure by enabling the Guest account, turning off the firewall, enabling Remote Desktop, and adding another administrator. I checked that the audit found each change, fixed each issue, and ran the audit again. The table below shows the results before and after.

| Check | Before | After |
| --- | --- | --- |
| Firewall on for all profiles | | |
| Guest account disabled | | |
| Two or fewer administrators | | |
| Minimum password length of 12 | | |
| Account lockout configured | | |
| Remote Desktop disabled | | |
| User Account Control enabled | | |
| SMB version 1 disabled | | |
| Defender real-time protection on | | |
| No risky ports listening | | |

### Screenshots

<!-- Add 3 to 5 numbered screenshots here: the first audit, the weakened machine failing, and the final audit passing. Add one sentence under each. -->

## Limits

These ten checks cover only a small part of what a full baseline like the CIS Benchmarks includes, which has hundreds of settings. This script only reads settings and does not change them. Also, domain-joined machines are managed by Group Policy from a server.
