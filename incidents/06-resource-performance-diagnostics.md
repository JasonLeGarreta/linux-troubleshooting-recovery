# Incident 06 - Resource and Performance Diagnostics

## Incident Summary

- **Host:** servera.exam.local
- **Platform:** Rocky Linux 10.1
- **Incident Type:** Resource and Performance Degradation
- **Affected Resource:** CPU
- **Incident Classification:** Controlled Lab Simulation
- **Status:** Resolved

## Problem Description

A controlled CPU-intensive workload was introduced to simulate system performance degradation and demonstrate resource monitoring, process identification, and recovery techniques.

The server contained one virtual CPU, making sustained CPU utilization a potential performance bottleneck.

## Baseline Assessment

Before introducing the simulated workload, system resources were evaluated.

- CPU cores: 1
- One-minute load average: 0.00
- CPU idle: 98-100%
- Available memory: 1.3 GiB
- Swap usage: 0
- Root filesystem utilization: 27%
- Failed system services: 0

No existing resource bottlenecks were identified.

## Incident Simulation

A CPU-intensive background process was introduced using:

```bash
yes > /dev/null &
echo $!
```

The process was assigned PID 2198.

## Diagnostic Investigation

- Examined system load averages using `uptime`.
- Identified available CPU cores using `nproc`.
- Examined memory utilization using `free`.
- Verified swap utilization using `swapon`.
- Examined filesystem capacity using `df`.
- Identified resource-intensive processes using `ps`.
- Monitored CPU utilization and I/O activity using `vmstat`.
- Checked for failed system services using `systemctl`.

## Root Cause

The simulated background process `yes`, PID 2198, consumed approximately 89.9% CPU over its lifetime.

Interval-based monitoring showed sustained CPU saturation with 0% idle CPU.

No significant memory pressure, swap activity, or storage I/O wait was identified.

The CPU-intensive process was isolated as the source of resource contention.

## Remediation

Verified the process identity before requesting normal termination using SIGTERM.

```bash
ps -p 2198 -o pid,user,comm,%cpu
kill -TERM 2198
```

No forced termination, service restart, or system reboot was required.

## Recovery Verification

| Metric | During Incident | After Recovery |
|---|---|---|
| CPU idle | 0% | 98-100% |
| CPU-intensive process | Active | Terminated |
| One-minute load average | 0.94 | 0.58 |
| Available memory | 1.3 GiB | 1.3 GiB |
| Swap usage | 0 | 0 |
| I/O wait | 0% | 0% |

Post-remediation verification confirmed that the affected process was no longer running and that no failed system services were present.

Load averages continued to reflect previous activity while immediate CPU utilization returned to normal.

## Screenshot Evidence

### Diagnostic Investigation

![Performance Diagnosis](../screenshots/06a-performance-diagnosis.png)

### Successful Recovery

![Performance Recovery](../screenshots/06b-performance-recovery.png)

## Lessons Learned

- Establish a performance baseline before troubleshooting.
- Compare load averages against available CPU resources.
- Distinguish CPU saturation from memory and storage bottlenecks.
- Identify resource-intensive processes before terminating them.
- Prefer SIGTERM before considering forced termination.
- Understand the difference between historical load averages and current CPU utilization.
- Verify system health following remediation.

---

**Incident Status: Resolved**
