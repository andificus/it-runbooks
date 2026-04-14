# Offboard Employee

## Purpose
Ensure departing employees have all access revoked, equipment returned,
and data preserved in a consistent and secure manner.

---

## When To Use
- An employee is resigning or being terminated
- A contractor engagement is ending
- A temp or intern is leaving the environment

---

## Prerequisites

- Confirmed last day from HR
- Manager notified and aware of timeline
- Admin credentials available
- Decision made on data retention / mailbox handling

---

## Steps

### 1. Immediate Actions (Day of Departure)
- [ ] Disable AD account at end of last working day
- [ ] Remove from all security groups
- [ ] Revoke M365 active sessions (force sign out)
- [ ] Change password on AD account to prevent re-entry
- [ ] Disable MFA tokens

### 2. Email and M365
- [ ] Set up mailbox auto-reply with alternate contact
- [ ] Grant manager access to mailbox for 30 days
- [ ] Remove M365 license after mailbox review period
- [ ] Remove from Teams channels and shared mailboxes
- [ ] Remove from distribution groups

### 3. Access Revocation
- [ ] Remove VPN access
- [ ] Disable line of business application accounts
- [ ] Revoke SharePoint / shared drive permissions
- [ ] Remove from any external systems or portals
- [ ] Rotate any shared passwords the employee had access to

### 4. Equipment Recovery
- [ ] Collect laptop, phone, and peripherals
- [ ] Confirm return of any access badges or keys
- [ ] Wipe and reimage machine for redeployment
- [ ] Update asset inventory status

### 5. Data Preservation
- [ ] Confirm OneDrive / personal drive data transferred to manager
- [ ] Archive mailbox if required by policy
- [ ] Preserve any project files or documentation
- [ ] Confirm nothing business critical is lost before account deletion

### 6. Documentation
- [ ] Log offboarding in HR / IT system
- [ ] Record date account was disabled
- [ ] Note any exceptions or escalations
- [ ] Schedule AD account deletion after 30 day hold period

---

## Verification

- [ ] AD account is disabled and cannot log in
- [ ] M365 sessions are revoked
- [ ] All application access confirmed removed
- [ ] Equipment wiped and returned to inventory
- [ ] Manager has access to any required data
- [ ] Offboarding logged and signed off

---

## Notes

- For terminations, disable account immediately — do not wait until end of day
- Always confirm data preservation with manager before deleting anything
- Hold AD account for 30 days before deletion in case access is needed
- Shared passwords the employee knew should be rotated same day
- Related runbook: Onboard-NewEmployee.md