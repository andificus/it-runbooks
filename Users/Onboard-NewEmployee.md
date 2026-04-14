# Onboard New Employee

## Purpose
Ensure every new employee is set up consistently with the correct accounts,
access, equipment, and documentation from day one.

---

## When To Use
- A new employee is starting
- A contractor is being onboarded
- A temp or intern is joining the environment

---

## Prerequisites

- Signed offer letter / start date confirmed by HR
- Employee details provided: full name, title, department, manager, start date
- Equipment ordered and staged
- Admin credentials available

---

## Steps

### 1. Active Directory Account
- [ ] Create AD user account
  - First initial + last name format (e.g. jsmith)
  - Place in correct OU for department
  - Set temporary password and force change at logon
  - Set department, title, and manager fields
- [ ] Add to appropriate security groups
- [ ] Add to department distribution group in Exchange / M365

### 2. Microsoft 365
- [ ] Assign M365 license
- [ ] Confirm mailbox is provisioned
- [ ] Add to relevant Teams channels
- [ ] Add to shared mailboxes if required

### 3. Equipment Setup
- [ ] Image machine with standard build
- [ ] Join machine to domain
- [ ] Install required software per department
- [ ] Confirm Windows Update is current
- [ ] Label machine with asset tag and log in inventory

### 4. Access Provisioning
- [ ] Map network drives via GPO or login script
- [ ] Confirm SharePoint / shared drive access
- [ ] Set up MFA on M365 account
- [ ] Provision any line of business application accounts
- [ ] Set up VPN access if required

### 5. Communication
- [ ] Send welcome email with login credentials
- [ ] Notify manager that account and equipment are ready
- [ ] Provide IT contact info and helpdesk details

### 6. Documentation
- [ ] Log new asset in inventory system
- [ ] Record account creation in onboarding log
- [ ] Note any exceptions or special access granted

---

## Verification

- [ ] User can log into workstation with temporary password
- [ ] User is prompted to change password at first logon
- [ ] Email is working and receivable
- [ ] Network drives are mapped correctly
- [ ] User can access required applications
- [ ] MFA is configured and working

---

## Notes

- Always confirm start date with HR before creating accounts
- Do not provision access before the official start date
- If remote employee, coordinate equipment shipping at least 1 week early
- Related runbook: Offboard-Employee.md