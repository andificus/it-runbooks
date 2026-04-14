# IT Runbooks

A collection of IT operational runbooks covering common administration,
recovery, and maintenance procedures.

Written as if handing off to another engineer. Each runbook covers the
what, why, and step-by-step how.

---

## 📁 Structure

| Folder | Purpose |
|---|---|
| `ActiveDirectory/` | AD administration and recovery procedures |
| `Servers/` | Server build, maintenance, and recovery |
| `Backup/` | Backup procedures and restore steps |
| `Security/` | Security procedures and incident response |
| `Users/` | User onboarding, offboarding, and account management |

---

## 📌 Runbooks

### Active Directory
- **Recover-FailedDomainController** — Steps to recover a failed or unresponsive DC

### Servers
- **New-ServerSetupChecklist** — Standard build checklist for a new Windows Server

### Backup
- **Restore-VeeamBackup** — How to restore a VM from a Veeam backup

### Security
- **Rotate-ServiceAccountPasswords** — Safely rotate service account passwords

### Users
- **Onboard-NewEmployee** — Full onboarding procedure for a new hire
- **Offboard-Employee** — Full offboarding procedure for a departing employee

---

## 📝 Format

Each runbook follows this structure:
- **Purpose** — What this runbook is for
- **When to use it** — Triggers or scenarios
- **Prerequisites** — What you need before starting
- **Steps** — Numbered, actionable steps
- **Verification** — How to confirm success
- **Notes** — Gotchas, tips, and related runbooks