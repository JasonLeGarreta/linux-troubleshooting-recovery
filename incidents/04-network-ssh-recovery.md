# Incident 04 - Network and SSH Recovery

## Incident Summary

- **Host:** servera.exam.local
- **Platform:** Rocky Linux 10.1
- **Incident Type:** Network Connectivity
- **Affected Service:** SSH
- **Status:** Resolved

## Problem Description

The Windows host was unable to establish an SSH
connection to the Linux server.

## Diagnostic Investigation

- Examined network interfaces using ip address.
- Inspected routing tables using ip route.
- Verified SSH service status using systemctl.
- Confirmed TCP port 22 was listening using ss.
- Examined firewall rules using firewall-cmd.
- Tested remote connectivity using PowerShell.
- Inspected VirtualBox network adapter settings.
- Examined NetworkManager connection profiles.

## Root Cause

The Linux host-only interface was configured with
192.168.50.25/24, while the Windows host-only
adapter used 192.168.56.1/24.

The subnet mismatch caused Windows to attempt
connectivity through its Wi-Fi interface.

An unnecessary default gateway was also configured
on the Linux host-only interface.

## Remediation

1. Identified the affected NetworkManager profile.
2. Changed the host-only IP to 192.168.56.105/24.
3. Removed the unnecessary IPv4 default gateway.
4. Removed unnecessary DNS configuration.
5. Reactivated the connection using nmcli.
6. Preserved NAT connectivity through enp0s3.

## Recovery Verification

- Correct host-only subnet established.
- NAT default route preserved.
- TCP port 22 connectivity restored.
- Remote SSH authentication successful.
- Remote username and hostname verified.
- No SSH or firewall configuration changes required.

Recovery was verified without rebooting.
ICMP connectivity to Windows remained unverified.
A potentially shared SSH host key was identified
for separate security investigation.

## Screenshot Evidence

### Diagnostic Investigation

![Network Diagnosis](../screenshots/04a-network-ssh-diagnosis.png)

### Successful Recovery

![Network Recovery](../screenshots/04b-network-ssh-recovery.png)

## Lessons Learned

- Verify network connectivity before authentication.
- Inspect IP addresses and routing tables.
- Confirm virtual network adapter configurations.
- Distinguish network failures from service failures.
- Avoid unnecessary security configuration changes.
- Verify recovery through an actual remote login.

**Incident Status: Resolved**
