# Restore Veeam Backup

## Purpose
Restore a virtual machine from a Veeam backup to recover from failure,
corruption, or accidental deletion.

---

## When To Use
- A VM has failed and cannot be recovered in place
- Data has been accidentally deleted or corrupted
- A server needs to be rolled back to a previous state
- A bare metal or DR recovery is required

---

## Prerequisites

- Access to Veeam Backup and Replication console
- Valid backup exists for the target VM
- Sufficient storage available on target datastore
- Proxmox access to manage restored VM

---

## Steps

### 1. Open Veeam Console
- [ ] Log into BACKUP01 or connect to Veeam console remotely
- [ ] Navigate to Home > Backups > Disk
- [ ] Locate the target VM in the backup list
- [ ] Confirm available restore points and dates

### 2. Select Restore Type

For full VM restore:
- [ ] Right-click the VM > Restore > Entire VM
- [ ] Select restore point — use most recent clean point
- [ ] Choose restore mode:

        Restore to original location — overwrites existing VM
        Restore to new location — creates a new VM alongside existing

### 3. Configure Restore Settings
- [ ] Confirm target datastore has sufficient free space
- [ ] Set VM power state after restore:

        Power on VM automatically — recommended for DR
        Do not power on — recommended if further config needed

- [ ] Review restore summary before proceeding
- [ ] Click Finish to begin restore

### 4. Monitor Restore Progress
- [ ] Monitor restore job progress in Veeam console
- [ ] Expected duration depends on VM size — allow 30-60 minutes for typical VM
- [ ] Watch for any errors or warnings during restore

### 5. Post Restore Steps
- [ ] Power on restored VM if not set to auto power on
- [ ] Log into VM console via Proxmox
- [ ] Confirm OS boots cleanly
- [ ] Check Event Viewer for any critical errors
- [ ] Verify AD connectivity and domain join status:

        nltest /sc_verify:lab.local

- [ ] Confirm services specific to server role are running
- [ ] Verify network connectivity and DNS resolution:

        nslookup lab.local
        ping DC01

### 6. Replication Checks (DC Only)
- [ ] If restoring a Domain Controller run replication check:

        repadmin /showrepl
        dcdiag /test:replications

- [ ] Resolve any replication errors before returning to production

---

## Verification

- [ ] VM is online and responsive
- [ ] OS is booted and stable
- [ ] Server role is functioning correctly
- [ ] Network connectivity is confirmed
- [ ] No critical errors in Event Viewer
- [ ] Monitoring is showing server in Grafana
- [ ] Backup job has resumed for restored VM

---

## Notes

- Always verify the restore point date before starting — confirm it predates the issue
- For corrupted VMs try an earlier restore point if the most recent one fails
- After restoring a DC always run repadmin before returning to production
- Document the restore in the incident log including date, reason, and restore point used
- Related runbooks: Recover-FailedDomainController.md, New-ServerSetupChecklist.md