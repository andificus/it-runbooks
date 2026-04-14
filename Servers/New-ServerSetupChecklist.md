# New Server Setup Checklist

## Purpose
Ensure every new Windows Server is built consistently with the correct
configuration, security baseline, and documentation from the start.

---

## When To Use
- Deploying a new Windows Server VM
- Rebuilding an existing server from scratch
- Provisioning a server for a new role or service

---

## Prerequisites

- Proxmox access to create and manage VMs
- Windows Server ISO available
- IP address and hostname assigned and documented
- Server role defined and approved

---

## Steps

### 1. Create the VM in Proxmox
- [ ] Create new VM with appropriate CPU, RAM, and disk allocation
- [ ] Attach Windows Server ISO
- [ ] Set network adapter to correct VLAN
- [ ] Enable QEMU guest agent
- [ ] Start VM and complete Windows installation

### 2. Initial Windows Configuration
- [ ] Set hostname to match naming convention:

        Rename-Computer -NewName "SERVER01" -Restart

- [ ] Set static IP address:

        New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.0.20.14 -PrefixLength 24 -DefaultGateway 10.0.20.1
        Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.0.20.10

- [ ] Set timezone:

        Set-TimeZone -Name "Central Standard Time"

- [ ] Configure NTP to sync to DC:

        w32tm /config /manualpeerlist:10.0.20.10 /syncfromflags:manual /update

### 3. Windows Updates
- [ ] Run Windows Update and install all available updates
- [ ] Reboot as required
- [ ] Confirm no critical updates remaining

### 4. Security Baseline
- [ ] Enable Windows Firewall on all profiles
- [ ] Disable Guest account:

        Disable-LocalUser -Name "Guest"

- [ ] Rename local Administrator account:

        Rename-LocalUser -Name "Administrator" -NewName "localadmin"

- [ ] Set strong password on local admin account
- [ ] Enable SMB signing:

        Set-SmbServerConfiguration -RequireSecuritySignature $true -Force

- [ ] Disable SMBv1:

        Set-SmbServerConfiguration -EnableSMB1Protocol $false -Force

### 5. Domain Join
- [ ] Join server to domain:

        Add-Computer -DomainName "lab.local" -Credential (Get-Credential) -Restart

- [ ] Confirm machine appears in correct OU in AD
- [ ] Move to correct OU if needed

### 6. Role Installation
- [ ] Install required Windows roles and features for server purpose
- [ ] Configure role-specific settings per relevant runbook
- [ ] Confirm role is functioning correctly

### 7. Monitoring
- [ ] Install Windows Exporter for Prometheus:

        winget install prometheus-community.windows_exporter

- [ ] Add server to Prometheus scrape config on MON01
- [ ] Confirm metrics are appearing in Grafana

### 8. Backup
- [ ] Add VM to Veeam backup job
- [ ] Run first manual backup and verify
- [ ] Confirm backup appears in Veeam console

### 9. Documentation
- [ ] Add server to VM inventory in server-roles.md
- [ ] Record IP, hostname, and role in network documentation
- [ ] Log build date and engineer name in asset log

---

## Verification

- [ ] Server is reachable by hostname and IP
- [ ] Server is domain joined and appears in AD
- [ ] Windows Firewall is enabled
- [ ] All Windows Updates are current
- [ ] Server appears in Grafana monitoring
- [ ] Server is included in Veeam backup job
- [ ] Documentation is updated

---

## Notes

- Always follow naming convention — consistency matters at scale
- Never disable Windows Firewall to fix a connectivity issue
- Document every exception or deviation from this checklist
- Related runbooks: Recover-FailedDomainController.md, Restore-VeeamBackup.md