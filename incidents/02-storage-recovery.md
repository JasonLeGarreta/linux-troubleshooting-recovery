# Incident 02 - Storage and Filesystem Recovery

## Incident Summary

- **Host:** servera.exam.local
- **Platform:** Rocky Linux 10.1
- **Incident Type:** LVM and Filesystem Storage
- **Status:** Resolved

## Problem Description

An existing archive logical volume was active but
not mounted, making its filesystem unavailable
through a mount point.

## Diagnostic Investigation

- Examined storage devices using lsblk.
- Reviewed LVM configuration using pvs, vgs, and lvs.
- Identified the filesystem and UUID using blkid.
- Checked existing mounts using findmnt.
- Inspected /etc/fstab for persistent mount entries.
- Examined existing archive directory contents.

## Root Cause

The lvarchive logical volume contained a valid XFS
filesystem but lacked an active mount and persistent
mount configuration.

## Remediation

1. Identified an existing backup file in /archive.
2. Created /mnt/archive as a separate mount point
   to avoid hiding the existing backup.
3. Mounted the existing logical volume without formatting.
4. Backed up /etc/fstab.
5. Configured a persistent UUID-based mount entry.
6. Reloaded systemd configuration.
7. Validated the configuration and tested remounting.

## Recovery Verification

- Logical volume active and accessible.
- XFS filesystem mounted with read-write access.
- UUID-based persistent mount configuration verified.
- Filesystem capacity and availability confirmed.
- Original backup file remained accessible.
- No existing filesystems were formatted.

Persistence was tested by unmounting and mounting
through /etc/fstab without rebooting.

## Screenshot Evidence

### Diagnostic Investigation

![Storage Diagnosis](../screenshots/02a-storage-diagnosis.png)

### Successful Recovery

![Storage Recovery](../screenshots/02b-storage-recovery.png)

## Lessons Learned

- Inspect existing storage before making changes.
- Never format an existing filesystem unnecessarily.
- Check directory contents before mounting over them.
- Use UUIDs for persistent filesystem configuration.
- Verify storage accessibility after remediation.

**Incident Status: Resolved**
