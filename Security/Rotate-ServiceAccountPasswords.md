# Rotate Service Account Passwords

## Purpose
Safely rotate passwords for service accounts without causing application
or service outages across the environment.

---

## When To Use
- Scheduled password rotation per security policy
- A service account password has been compromised or exposed
- An employee with knowledge of service account passwords has left
- Security audit requires password rotation

---

## Prerequisites

- List of all service accounts and the services they run
- Admin credentials for AD and affected applications
- Change window approved or outage risk accepted
- Rollback plan in place if services fail after rotation

---

## Steps

### 1. Identify All Service Account Dependencies
- [ ] Pull list of all service accounts from AD:

        Get-ADUser -Filter {ServicePrincipalName -ne "$null"} -Properties ServicePrincipalName | Select Name, SamAccountName

- [ ] Document every service, scheduled task, and application using the account
- [ ] Identify all servers where the account is configured
- [ ] Confirm no active jobs or processes are running before proceeding

### 2. Generate New Password
- [ ] Generate a strong password meeting policy requirements
  - Minimum 16 characters
  - Uppercase, lowercase, numbers, and symbols
  - Do not reuse previous passwords
- [ ] Store new password securely in password manager before making any changes

### 3. Update Password in Active Directory
- [ ] Reset password in AD:

        Set-ADAccountPassword -Identity "svc-account" -NewPassword (ConvertTo-SecureString "NewPassword123!" -AsPlainText -Force) -Reset

- [ ] Confirm password does not expire if required:

        Set-ADUser -Identity "svc-account" -PasswordNeverExpires $true

### 4. Update Password on Each Dependent System

For Windows Services:
- [ ] Open Services.msc on each affected server
- [ ] Locate services running under the account
- [ ] Right-click > Properties > Log On tab
- [ ] Enter new password and confirm
- [ ] Restart the service and confirm it starts cleanly

For Scheduled Tasks:
- [ ] Open Task Scheduler on each affected server
- [ ] Locate tasks running under the account
- [ ] Right-click > Properties > General tab
- [ ] Click Change User or Group and re-enter credentials with new password
- [ ] Run task manually to confirm it executes successfully

For Applications:
- [ ] Update credentials in application config files or admin consoles
- [ ] Restart application services after update
- [ ] Confirm application is functioning correctly

### 5. Verify All Services Are Running
- [ ] Check all affected services are running on each server:

        Get-Service | Where-Object {$_.Status -eq "Stopped"} | Select Name, Status

- [ ] Confirm no errors in Event Viewer related to logon failures:

        Get-WinEvent -LogName Security -FilterHashtable @{Id=4625} | Select TimeCreated, Message -First 20

- [ ] Test application functionality end to end

---

## Verification

- [ ] AD password has been updated successfully
- [ ] All dependent services are running
- [ ] All scheduled tasks are executing successfully
- [ ] All applications are functioning correctly
- [ ] No logon failure events in Security event log
- [ ] New password is stored in password manager

---

## Notes

- Never rotate service account passwords during business hours if avoidable
- Always document every system the account is used on before starting
- If a service fails after rotation check Event Viewer for logon failure event ID 4625
- Keep the old password available for 24 hours in case rollback is needed
- Related runbooks: Offboard-Employee.md, New-ServerSetupChecklist.md