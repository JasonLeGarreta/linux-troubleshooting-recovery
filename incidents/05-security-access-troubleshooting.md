# Incident 05 - Security and Access Troubleshooting

## Incident Summary

- **Host:** servera.exam.local
- **Platform:** Rocky Linux 10.1
- **Incident Type:** Security and Access Control
- **Affected Service:** Apache HTTP Server
- **Status:** Resolved

## Problem Description

The Apache web server was operational, but remote clients were unable to access the application through TCP port 8088.

## Diagnostic Investigation

- Verified SELinux was operating in enforcing mode.
- Confirmed Apache service was active.
- Examined filesystem permissions and SELinux contexts.
- Reviewed SELinux audit logs for access denials.
- Identified Apache listening ports using `ss`.
- Examined Apache configuration files.
- Verified authorized SELinux ports using `semanage`.
- Tested local HTTP connectivity using `curl`.
- Tested remote connectivity using PowerShell.
- Examined active firewall rules and service definitions.

## Root Cause

Apache was configured to listen on TCP ports 8088 and 9090.

Both ports were authorized by SELinux and returned HTTP 200 OK locally.

However, the firewall did not permit incoming connections on TCP port 8088.

Port 9090 was accessible because the enabled Cockpit firewall service permitted that port.

The standard HTTP firewall service permitted port 80 rather than the custom Apache port.

## Remediation

Added a permanent firewall rule for the authorized application port and reloaded the firewall.

```bash
firewall-cmd --zone=public --permanent --add-port=8088/tcp
firewall-cmd --reload
```

No Apache configuration changes or SELinux policy modifications were required.

## Recovery Verification

- Runtime firewall rule verified.
- Permanent firewall rule verified.
- Remote TCP connectivity successfully restored.
- Remote HTTP request returned HTTP 200 OK.
- SELinux remained in enforcing mode.
- Existing firewall services remained unchanged.

The new firewall rule applies to both network interfaces assigned to the public zone.

Recovery was verified without restarting Apache or rebooting the server. Persistence across a reboot was not independently tested.

## Screenshot Evidence

### Diagnostic Investigation

![Security Access Diagnosis](../screenshots/05a-security-access-diagnosis.png)

### Successful Recovery

![Security Access Recovery](../screenshots/05b-security-access-recovery.png)

## Lessons Learned

- An active service does not guarantee remote access.
- Compare local and remote connectivity results.
- Distinguish firewall restrictions from SELinux denials.
- Examine firewall service definitions before adding rules.
- Apply targeted security changes rather than disabling security controls.
- Verify both runtime and permanent configurations.
- Confirm recovery from the remote client.

---

**Incident Status: Resolved**
