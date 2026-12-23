# Incident 03 - Systemd Service Failure Recovery

## Incident Summary

- **Host:** servera.exam.local
- **Platform:** Rocky Linux 10.1
- **Incident Type:** Systemd Service Failure
- **Affected Service:** rpc-statd.service
- **Status:** Resolved

## Problem Description

The rpc-statd service failed to start, affecting
the NFS status monitoring service used for
NFSv2 and NFSv3 locking.

## Diagnostic Investigation

- Identified failed services using systemctl.
- Examined service status and exit codes.
- Reviewed service logs using journalctl.
- Verified package integrity using rpm -V.
- Retrieved original directory permissions and
  ownership from the RPM package database.

## Root Cause

Required NFS state directories were missing,
preventing rpc-statd from initializing its
state information.

## Remediation

1. Recreated the missing NFS state directories.
2. Restored original directory permissions.
3. Assigned the correct ownership and groups.
4. Restored SELinux file contexts using restorecon.
5. Restarted the rpc-statd service.

## Recovery Verification

- rpc-statd service returned to an active state.
- Zero failed systemd services remained.
- RPM package verification passed.
- Directory permissions and ownership verified.
- SELinux file contexts restored.
- No package reinstallation required.

Recovery was verified without rebooting.
Previously lost NFS state data was not recovered.

## Screenshot Evidence

### Diagnostic Investigation

![Service Diagnosis](../screenshots/03a-service-failure-diagnosis.png)

### Successful Recovery

![Service Recovery](../screenshots/03b-service-failure-recovery.png)

## Lessons Learned

- Review service logs before attempting repairs.
- Use RPM verification to identify missing files.
- Retrieve original permissions from package metadata.
- Restore SELinux contexts after recreating directories.
- Verify service health and package integrity.

**Incident Status: Resolved**
