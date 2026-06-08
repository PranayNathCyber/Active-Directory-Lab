# 🏰 Active Directory Attack & Defense Lab

> **Enterprise Windows domain environment with Wazuh SIEM integration — covering domain deployment, organizational design, user management, GPO security hardening, and live security monitoring across 5 structured phases.**

---

## 📊 Lab Summary

| Metric | Value |
|---|---|
| Domain | corp.local |
| Domain Controller | DC01 (Windows Server 2019) |
| Domain Workstation | WIN10-PRO (Windows 10 Pro) |
| SIEM Platform | Wazuh 4.8.0 (Ubuntu 22.04) |
| OUs Created | Employees, HR, IT, Servers, Workstations |
| GPO Applied | Corp Security Baseline |
| Events Ingested (24hr) | 559–563 |
| MITRE Techniques Detected | 6 |
| Phases Completed | 5 of 5 ✅ |

---

## 🎯 Objective

Build a realistic enterprise Active Directory environment from scratch, harden it using Group Policy, and validate end-to-end security monitoring through Wazuh SIEM. The lab serves as the foundation for adversarial attack simulation (Kerberoasting, Pass-the-Hash, BloodHound) in subsequent phases.

**Target roles this project supports:** SOC Analyst · Detection Engineer · Penetration Tester · Blue Team Analyst

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                  VirtualBox Host-Only Network                     │
│                       192.168.56.0/24                             │
│                                                                   │
│  ┌──────────────────┐   ┌──────────────────┐  ┌───────────────┐  │
│  │  DC01            │   │  WIN10-PRO        │  │  Ubuntu SIEM  │  │
│  │  192.168.56.110  │◄──│  192.168.56.120   │  │  192.168.56   │  │
│  │                  │   │                   │  │    .102       │  │
│  │  Windows Server  │   │  Windows 10 Pro   │  │               │  │
│  │  2019            │   │  corp.local       │  │  Wazuh        │  │
│  │  AD DS + DNS     │   │  Wazuh Agent 004  │  │  Docker Stack │  │
│  │  GPO Controller  │   │  Sysmon           │  │               │  │
│  └──────────────────┘   └──────────────────┘  └───────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

### Active Directory Structure

```
corp.local
├── Builtin
├── Computers
├── Domain Controllers
│   └── DC01
├── Employees (OU)
├── HR (OU)
├── IT (OU)
├── Servers (OU)
├── Users
└── Workstations (OU)
    └── WIN10-PRO
```

---

## ✅ Phase Completion Status

### Phase 1 — Active Directory Infrastructure
- [x] Windows Server 2019 deployed in VirtualBox
- [x] AD DS role installed and configured
- [x] DNS role installed and integrated with AD
- [x] corp.local domain created (Windows Server 2016 functional level)
- [x] DC01 promoted to Domain Controller
- [x] DC01 IP: 192.168.56.110 confirmed

### Phase 2 — Organizational Structure
- [x] OUs created: Employees, HR, IT, Servers, Workstations
- [x] Enterprise OU hierarchy established
- [x] WIN10-PRO joined to corp.local domain
- [x] Domain authentication verified (corp\administrator)

### Phase 3 — User & Account Management
- [x] Domain user accounts created
- [x] Test user account created
- [x] Users placed in correct OUs
- [x] Domain authentication tested and validated

### Phase 4 — Security Hardening via GPO
- [x] Corp Security Baseline GPO created
- [x] Password complexity enabled
- [x] Minimum password length configured
- [x] Account lockout policy configured
- [x] Audit logging enabled (logon, account, policy change)
- [x] GPO linked to corp.local domain
- [x] gpupdate /force applied and verified
- [x] gpresult /r confirmed policy application on WIN10-PRO

### Phase 5 — Monitoring & Validation
- [x] Wazuh agent active on WIN10-PRO
- [x] Failed login attempts generated and detected
- [x] Successful login events captured
- [x] Domain user account events visible in Wazuh
- [x] Group membership change alerts confirmed
- [x] 559–563 events ingested from WIN10-PRO in 24 hours

---

## 🗺️ MITRE ATT&CK Coverage

| Technique ID | Name | Tactic | Status |
|---|---|---|---|
| T1078 | Valid Accounts | Initial Access / Defense Evasion | ✅ Detected |
| T1136 | Create Account | Persistence | ✅ Detected |
| T1098 | Account Manipulation | Persistence | ✅ Detected |
| T1110 | Brute Force | Credential Access | ✅ Detected |
| T1484 | Domain Policy Modification | Defense Evasion | ✅ Detected |
| T1565.001 | Stored Data Manipulation | Impact | ✅ Detected |
| T1558.003 | Kerberoasting | Credential Access | 🔲 Planned |
| T1550.002 | Pass-the-Hash | Lateral Movement | 🔲 Planned |
| T1557.001 | NTLM Relay | Credential Access | 🔲 Planned |
| T1003.006 | DCSync | Credential Access | 🔲 Planned |

---

## 🔐 GPO Security Controls

| Control | Policy | Framework Reference |
|---|---|---|
| Password Complexity | Enabled — mixed case, numbers, symbols | NIST SP 800-53 IA-5 / CIS Control 5 |
| Minimum Password Length | Configured | NIST SP 800-53 IA-5 |
| Account Lockout Threshold | Configured | NIST SP 800-53 AC-7 / CIS Control 6 |
| Audit Logon Events | Enabled | NIST SP 800-53 AU-2 / CIS Control 8 |
| Audit Account Management | Enabled | NIST SP 800-53 AU-2 |
| Audit Policy Change | Enabled | NIST SP 800-53 AU-2 |

---

## 📸 Screenshots

### Phase 1 — AD Infrastructure
| File | Description |
|---|---|
| [`Phase-1/screenshots/01_dc01_verified.png`](Phase-1/screenshots/01_dc01_verified.png) | DC01 PowerShell — hostname, domain=CORP, IP=192.168.56.110 |
| [`Phase-1/screenshots/02_adds_installed.png`](Phase-1/screenshots/02_adds_installed.png) | Server Manager — AD DS role active on DC01 |
| [`Phase-1/screenshots/03_dns_installed.png`](Phase-1/screenshots/03_dns_installed.png) | Server Manager — DNS role active on DC01 |

### Phase 2 — Organizational Structure
| File | Description |
|---|---|
| [`Phase-2/screenshots/01_ad_ous_users.png`](Phase-2/screenshots/01_ad_ous_users.png) | AD Users & Computers — corp.local with all OUs |
| [`Phase-2/screenshots/02_win10pro_domain_joined.png`](Phase-2/screenshots/02_win10pro_domain_joined.png) | System Properties — WIN10-PRO joined to corp.local |
| [`Phase-2/screenshots/03_domain_user_login.png`](Phase-2/screenshots/03_domain_user_login.png) | PowerShell whoami — corp\administrator confirmed |

### Phase 3 — User Management
| File | Description |
|---|---|
| [`Phase-3/screenshots/01_users_created.png`](Phase-3/screenshots/01_users_created.png) | AD showing domain users created in correct OUs |
| [`Phase-3/screenshots/02_user_auth_test.png`](Phase-3/screenshots/02_user_auth_test.png) | Domain user authentication validated on WIN10-PRO |

### Phase 4 — GPO Hardening
| File | Description |
|---|---|
| [`Phase-4/screenshots/01_gpo_created.png`](Phase-4/screenshots/01_gpo_created.png) | GPMC — Corp Security Baseline GPO linked to corp.local |
| [`Phase-4/screenshots/02_password_policy.png`](Phase-4/screenshots/02_password_policy.png) | Password complexity and length settings |
| [`Phase-4/screenshots/03_lockout_policy.png`](Phase-4/screenshots/03_lockout_policy.png) | Account lockout threshold and duration |
| [`Phase-4/screenshots/04_audit_policy.png`](Phase-4/screenshots/04_audit_policy.png) | Audit logging — logon, account, policy events enabled |
| [`Phase-4/screenshots/05_gpupdate.png`](Phase-4/screenshots/05_gpupdate.png) | gpupdate /force + gpresult /r confirming policy applied |

### Phase 5 — Monitoring & Validation
| File | Description |
|---|---|
| [`Phase-5/screenshots/01_wazuh_events.png`](Phase-5/screenshots/01_wazuh_events.png) | Wazuh Discover — domain security events from WIN10-PRO |
| [`Phase-5/screenshots/02_agent_active.png`](Phase-5/screenshots/02_agent_active.png) | Wazuh Endpoints — WIN10-PRO Agent 004 active |

---

## 📁 Repository Structure

```
Active-Directory-Lab/
│
├── Phase-1-AD-Infrastructure/
│   └── screenshots/
│
├── Phase-2-Organizational-Structure/
│   └── screenshots/
│
├── Phase-3-User-Management/
│   └── screenshots/
│
├── Phase-4-GPO-Hardening/
│   └── screenshots/
│
├── Phase-5-Monitoring-Validation/
│   └── screenshots/
│
├── sigma-rules/                    ← Detection rules (coming with attack phases)
│
├── reports/
│   └── AD_Lab_Report_Pranay_Nath.docx
│
└── README.md
```

---

## 🔍 Key Findings

- **GPO enforcement confirmed** — Corp Security Baseline policy applied successfully to WIN10-PRO via gpupdate, with gpresult validating all controls active
- **Domain user account creation (Level 8)** and **group membership changes (Level 5)** auto-detected by Wazuh — critical signals for persistence and privilege escalation monitoring
- **Failed authentication (Event ID 4625)** reliably generated Level 5 alerts — baseline established for brute-force detection rules in attack simulation phases
- **559–563 events ingested per 24-hour window** from WIN10-PRO confirms stable monitoring pipeline from domain workstation to SIEM
- **6 MITRE ATT&CK techniques** detected across Phases 1–5 without any custom rules — demonstrates Wazuh's out-of-the-box detection coverage against standard AD activity

---

## 📄 Full Report

Complete professional documentation with embedded screenshots available in:
[`reports/AD_Lab_Report_Pranay_Nath.docx`](reports/AD_Lab_Report_Pranay_Nath.docx)

---

## 🔗 Related Projects

- [Home SOC Lab — Wazuh SIEM & Sysmon Integration](https://github.com/PranayNathCyber/HOME-SOC-LAB) ← Project 1

---

## 👤 Author

**Pranay Nath**
M.S. Cybersecurity | University of North Texas | Expected Dec 2026
OPT/STEM OPT Eligible — 3 years, no sponsorship required

[![LinkedIn](https://img.shields.io/badge/LinkedIn-pranay--nath-blue?logo=linkedin)](https://linkedin.com/in/pranay-nath)
[![GitHub](https://img.shields.io/badge/GitHub-PranayNathCyber-black?logo=github)](https://github.com/PranayNathCyber)
[![Email](https://img.shields.io/badge/Email-nathpranoy%40gmail.com-red?logo=gmail)](mailto:nathpranoy@gmail.com)

---

## 📚 References

- [Microsoft AD DS Documentation](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/)
- [Wazuh Documentation](https://documentation.wazuh.com/)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [NIST SP 800-53](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)
- [CIS Benchmarks for Windows](https://www.cisecurity.org/cis-benchmarks/)
- [Impacket Suite](https://github.com/fortra/impacket)
- [BloodHound Documentation](https://bloodhound.readthedocs.io/)
