# linux-ops-guide
Scenario based Linux troubleshooting runbook and break/fix post-mortems covering permissions, services, networking, and automation.
# Linux Operations & Troubleshooting Guide

A practical, scenario-based Linux reference and incident log built from hands on lab work. Rather than listing commands alphabetically, every section is organized around common production symptoms access errors, unresponsive services, closed ports, and broken scheduled jobs.

## What's Inside

| Resource | Focus |
| :--- | :--- |
| [RUNBOOK.md](./RUNBOOK.md) | Day-to-day Linux commands grouped by troubleshooting scenario |
| [Incident 01: Directory Lockout](./post-mortems/01-directory-lockout.md) | Why `chmod 400` breaks directory access and how to restore traversal |
| [Incident 02: Local Listener Failure](./post-mortems/02-local-listener-failure.md) | Diagnosing `Could not connect` errors when testing TCP ports with `nc` |

## Topics Covered
- File system navigation, log filtering, and config comparisons (`find`, `grep`, `diff`, `comm`)
- Permissions, ownership, and privilege boundaries (`chmod`, `chown`, `sudo`, `setuid`)
- Process control, `systemd` services, and log auditing (`top`, `kill`, `systemctl`, `journalctl`)
- SSH workflows, port testing, and TLS checks (`ssh`, `nc`, `nmap`, `openssl`)
- Package management, `cron` jobs, and Bash scripting (`apt`, `dnf`, `/etc/cron.d/`)