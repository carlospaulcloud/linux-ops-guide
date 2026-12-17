# Linux Troubleshooting Guide

## 1. Finding Files, Filtering Output & Comparing Configs
Use when tracking down configs, parsing noisy files, or checking what changed between backups.

| Scenario | Command | Why / Notes |
| :--- | :--- | :--- |
| Find files by size/owner/type | `find /path -type f -size 1033c 2>/dev/null` | Redirecting stderr hides `Permission denied` noise. |
| Search text inside files | `grep -rn "error" /var/log/` | `-r` searches recursively; `-n` prints line numbers. |
| Find unique lines in a file | `sort data.txt \| uniq -u` | `uniq` only spots adjacent duplicates, so sort first. |
| Compare two config files | `diff old.conf new.conf` | Shows line-by-line changes (`<` file 1, `>` file 2). |
| Audit two sorted lists | `comm file1.txt file2.txt` | Splits output into unique-1, unique-2, and shared columns. |
| Extract compressed archives | `tar -xvf archive.tar` / `gzip -d file.gz` | Check `file <name>` first to verify actual archive type. |

---

## 2. Fixing Access, Permissions & Ownership Errors
Use when hitting `Permission denied`, SSH key rejections, or multi-user folder issues.

| Scenario | Command | Why / Notes |
| :--- | :--- | :--- |
| Inspect permissions & owner | `ls -la /path` | Leading `d` = directory; `s` in owner execute = `setuid`. |
| Baseline directory access | `chmod 755 /srv/app` | Directories require execute (`x`) to `cd` into or traverse. |
| Baseline file access | `chmod 644 config.yml` | Owner read/write; group and others read-only. |
| Lock down SSH private key | `chmod 400 prod.pem` | SSH refuses keys readable by group or others. |
| Change owner and group | `sudo chown ec2-user:webadmins app.conf` | Fixes service/user mismatch after root-created edits. |
| Check effective user/groups | `id` / `whoami` | Confirms current identity and group membership. |
| Raw device vs mounted drive | `/dev` vs `/mnt` or `/media` | `/dev` is the hardware node; browse files at the mount point. |

---

## 3. Diagnosing High CPU, Crashed Services & Logs
Use when a server slows down, a daemon stops responding, or an auth issue pops up.

| Scenario | Command | Why / Notes |
| :--- | :--- | :--- |
| Watch live CPU/RAM usage | `top` | Spot runaway PIDs quickly (`q` to quit). |
| List running processes | `ps aux \| grep nginx` | Find exact PID and owner of a specific process. |
| Gracefully stop vs force kill | `kill 6420` → `kill -9 6420` | Always try default `SIGTERM` before `SIGKILL` (`-9`). |
| Apply config & verify service | `sudo systemctl restart nginx && systemctl status nginx` | Confirm active state right after config edits. |
| Auto-start service on reboot | `sudo systemctl enable nginx` | Prevents outages after overnight patches/reboots. |
| Stream live SSH auth attempts | `tail -f /var/log/auth.log` | `-f` follows new log entries in real time. |
| Inspect `systemd` service logs | `sudo journalctl -u nginx` | Pulls startup crashes and unit-specific errors. |

---

## 4. Testing Ports, SSH Access & Network Connections
Use when services are unreachable, logins drop immediately, or firewalls block traffic.

| Scenario | Command | Why / Notes |
| :--- | :--- | :--- |
| SSH with private key & port | `ssh -i key.pem user@host -p 2220` | Always verify key permissions (`400` or `600`) first. |
| Run one remote command | `ssh user@host "cat /path/file"` | Skips interactive `.bashrc` startup scripts. |
| Spin up temporary TCP listener | `nc -l -p 60000` | Tests inbound reachability on high ports (`1025–65535`). |
| Connect to a TCP port | `nc localhost 60000` | Quick client test for open ports/services. |
| Connect over SSL/TLS | `openssl s_client -connect host:port` | Tests encrypted endpoints where plain `nc` fails. |
| Scan open ports on a host | `nmap -p 31000-32000 localhost` | Identifies which ports are actively listening. |
| Run listener in background | `cmd &` / `jobs` / `fg` / `kill %1` | Lets one terminal handle background and foreground tasks. |

---

## 5. Package Management, Scheduled Jobs & Automation
Use when provisioning instances, patching packages, or tracing automated scripts.

| Scenario | Command | Why / Notes |
| :--- | :--- | :--- |
| Refresh & patch Ubuntu/Debian | `sudo apt update && sudo apt upgrade -y` | `update` only refreshes indexes; `upgrade` installs patches. |
| Wipe package + broken configs | `sudo apt purge nginx` | `remove` leaves `/etc/` configs behind; `purge` clears them. |
| Install unattended (Amazon Linux) | `sudo dnf install -y git` | `-y` prevents startup scripts from hanging at prompts. |
| Audit system cron jobs | `ls -la /etc/cron.d/` | Check schedule, run-as user, and target script path. |
| Preserve perms when copying | `cp -p script.sh /target/dir/` | Keeps `755` execute bits intact for drop-box/cron handoffs. |
| Write a script without an editor | `cat << 'EOF' > run.sh ... EOF` | Single-quoted `'EOF'` prevents premature `$var` expansion. |
| Parse piped command output | `echo "text" \| md5sum \| cut -d ' ' -f 1` | Splits output on spaces (`-d`) and grabs field 1 (`-f 1`). |