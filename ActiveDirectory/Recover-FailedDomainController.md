# Recover Failed Domain Controller

## Purpose
Restore a failed or unresponsive Domain Controller to bring Active Directory
services back online with minimal disruption to the environment.

---

## When To Use
- Domain Controller is unresponsive or will not boot
- AD authentication is failing across the environment
- DNS resolution is failing for domain-joined machines
- DC has suffered hardware failure or corruption

---

## Prerequisites

- Admin credentials available (local administrator at minimum)
- Access to Veeam or backup solution
- At least one other DC available (if multi-DC environment)
- Access to Proxmox or hypervisor console

---

## Steps

### 1. Assess the Situation
- [ ] Confirm the DC is truly down and not just slow to respond
- [ ] Check Proxmox console for VM status
- [ ] Check if any other DCs are online and handling auth
- [ ] Identify if DNS is still resolving for the domain
- [ ] Check event logs on any surviving DCs for replication errors

### 2. Attempt Recovery on Existing VM
- [ ] Try a clean reboot from Proxmox console
- [ ] If VM boots, check Event Viewer for critical errors
- [ ] Run the following to check AD services:

        Get-Service adws,kdc,netlogon,dns | Select Name,Status

- [ ] Restart any stopped services:

        Restart-Service adws,kdc,netlogon,dns

- [ ] Check replication status:

        repadmin /showrepl
        repadmin /replsummary

### 3. Restore from Veeam Backup
- [ ] Open Veeam Backup and Replication console
- [ ] Navigate to Home > Backups
- [ ] Right-click failed DC > Restore > Entire VM
- [ ] Select most recent clean restore point
- [ ] Restore to original location or new datastore
- [ ] Power on restored VM and monitor boot

### 4. Post Restore Verification
- [ ] Confirm DC boots and AD services are running
- [ ] Check DNS is resolving correctly:

        nslookup lab.local

- [ ] Check replication with surviving DCs:

        repadmin /replsummary
        dcdiag /test:replications

- [ ] Confirm domain-joined machines can authenticate
- [ ] Log on with a domain account to verify

### 5. If Recovery is Not Possible
- [ ] Seize FSMO roles on surviving DC if primary DC is unrecoverable:

        ntdsutil
        roles
        connections
        connect to server DC02
        quit
        seize all roles
        quit
        quit

- [ ] Build replacement DC from scratch
- [ ] Promote new server to DC:

        Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
        Install-ADDSDomainController -DomainName "lab.local"

- [ ] Verify replication and DNS after promotion

---

## Verification

- [ ] DC is online and responsive
- [ ] AD authentication is working across the environment
- [ ] DNS is resolving correctly for domain-joined machines
- [ ] Replication is healthy between all DCs
- [ ] No critical errors in Event Viewer
- [ ] FSMO roles are held by correct DC:

        netdom query fsmo

---

## Notes

- Always check if a secondary DC is available before declaring a full outage
- Never forcefully demote a DC without seizing FSMO roles first
- After restoring from backup, always run repadmin to confirm replication health
- Document the incident and resolution in the incident log
- Related runbooks: New-ServerSetupChecklist.md, Restore-VeeamBackup.md