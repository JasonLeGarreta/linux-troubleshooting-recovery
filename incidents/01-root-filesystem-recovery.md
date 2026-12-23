# Incident 01 - Root Filesystem Recovery

## Incident Summary

- **Host:** servera.exam.local
- **Platform:** Rocky Linux 10.1
- **Severity:** High (lab assessment)
- **Status:** Resolved
- **Incident Type:** Filesystem and Boot Configuration

## Problem Description

The server booted with a read-only root filesystem,
preventing configuration changes and file creation.
Six systemd services were in a failed state.

## Diagnostic Investigation

- Examined filesystem mount options using findmnt.
- Reviewed kernel boot parameters.
- Inspected /etc/fstab.
- Examined kernel logs using journalctl.
- Reviewed the systemd remount service.

## Root Cause

The root filesystem entry was missing from /etc/fstab,
leaving the root filesystem mounted read-only after boot.

The original boot and LVM swap entries were also missing.

## Remediation

1. Remounted the root filesystem with read-write access.
2. Created a backup of /etc/fstab.
3. Restored the root filesystem entry.
4. Restored the boot and LVM swap entries.
5. Reloaded systemd configuration.
6. Validated filesystem configuration and activated swap.
7. Rebooted the server to verify persistence.

## Recovery Verification

- Server successfully rebooted.
- Root filesystem mounted read-write.
- Boot and reports filesystems mounted successfully.
- Both swap devices active, totaling 3 GB.
- File creation and removal test passed.
- Failed systemd services reduced from six to one.

The remaining rpc-statd service failure will be
investigated separately.

## Screenshot Evidence

### Diagnostic Investigation

![Diagnosis](../screenshots/01a-root-filesystem-diagnosis.png)

### Successful Recovery

![Recovery](../screenshots/01b-root-filesystem-recovery.png)

## Lessons Learned

- Validate persistent filesystem configuration.
- Back up configuration files before making changes.
- Verify corrective actions survive a reboot.
- Investigate underlying causes before repairing
  individual failed services.

**Incident Status: Resolved**
