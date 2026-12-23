# Incident 05 - Security and Access Troubleshooting

## Incident Summary

- **Host:** servera.exam.local
- **Platform:** Rocky Linux 10.1
- **Incident Type:** Security and Access Control
- **Affected Service:** Apache HTTP Server
- **Status:** Resolved

## Problem Description

The Apache web server was operational, but remote
clients were unable to access the application
through TCP port 8088.

## Diagnostic Investigation

- Verified SELinux was operating in enforcing mode.
- Confirmed Apache service was active.
- Examined filesystem permissions and SELinux contexts.
- Reviewed SELinux audit logs for access denials.
- Identified Apache listening ports using ss.
- Examined Apache configuration files.
- Verified authorized SELinux ports using semanage.
- Tested local HTTP connectivity using curl.
- Tested remote connectivity using PowerShell.
- Examined active firewall rules and service definitions.

## Root Cause

Apache was configured to listen on TCP ports
8088 and 9090.

Both ports were authorized by SELinux and
returned HTTP 200 OK locally.

However, the firewall did not permit incoming
connections on TCP port 8088.

Port 9090 was accessible because the enabled
Cockpit firewall service permitted that port.

The standard HTTP firewall service permitted
port 80 rather than the custom Apache port.

## Remediation

Added a permanent firewall rule for the authorized
application port and reloaded the firewall.

```bash
firewall-cmd --zone=public --permanent --add-port=8088/tcp
firewall-cmd --reload
