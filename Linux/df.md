# 🛡️ Linux Blue Team Investigation & Forensics Cheatsheet

> **Author:** Abdalrahman Mohamed
> **Purpose:** A professional, GitHub-ready Linux cheatsheet for **Blue Team**, **SOC**, **DFIR**, and **Incident Response** use.

---

## 📌 Scope of This Cheatsheet

* Live response & triage
* Threat hunting basics
* Persistence detection
* Evidence of execution
* System & user investigation
* Network & process analysis

---

# 1️⃣ System & OS Information

## OS Details

```bash
cat /etc/os-release
uname -a
hostnamectl
```

## Hostname & Time

```bash
cat /etc/hostname
cat /etc/timezone
date
timedatectl
```

---

# 2️⃣ User & Authentication Analysis

## User Accounts

```bash
cat /etc/passwd
```

## Groups

```bash
cat /etc/group
```

## Sudo Privileges

```bash
sudo cat /etc/sudoers
sudo ls /etc/sudoers.d/
```

## Login History

```bash
last
lastlog
who
w
```

## Authentication Logs

```bash
sudo cat /var/log/auth.log
sudo grep -i "fail\|invalid\|error" /var/log/auth.log*
```

---

# 3️⃣ Process Investigation

## Running Processes

```bash
ps aux
ps -AFH
ps -u <username>
ps -p <PID> -F
```

## Process Tree

```bash
pstree
pstree -p -s <PID>
```

## Real-Time Monitoring

```bash
top
top -u <user> -c
top -o %CPU
top -o TIME+
```

---

# 4️⃣ Network Investigation

## Netstat (Legacy but useful)

```bash
sudo netstat -tnp
```

* `-t` TCP
* `-n` No DNS resolution
* `-p` Show process

## ss (Modern Replacement)

```bash
sudo ss -tnp
sudo ss -tnp src 127.0.0.1
sudo ss -tnp dst 127.0.0.1
sudo ss -tnp sport == 4444
sudo ss -tnp dport == 4444
```

## Open Connections Summary

```bash
ss -s
```

---

# 5️⃣ File & Socket Analysis (lsof)

## Network Files

```bash
sudo lsof -i -n -P
```

## Per User

```bash
sudo lsof -u <username>
```

## Per Process

```bash
sudo lsof -p <PID>
```

## Deleted but Still Open Files (Malware Indicator)

```bash
sudo lsof +L1
```

---

# 6️⃣ Scheduled Tasks & Persistence (Cron)

## System Crontab

```bash
cat /etc/crontab
```

## Cron Directories

```bash
ls -al /etc | grep cron
ls -al /etc/cron.*
```

## User Crons

```bash
sudo ls -al /var/spool/cron/crontabs/
sudo crontab -u <user> -l
```

🔎 **Tip:** Use [https://crontab.guru](https://crontab.guru) to decode cron syntax

---

# 7️⃣ Services & Startup Persistence

## Init & Services

```bash
ls /etc/init.d/
systemctl list-units --type=service --state=running
```

## Startup Scripts

```bash
cat /etc/profile
cat /etc/bash.bashrc
cat ~/.bashrc
```

---

# 8️⃣ Evidence of Execution

## Bash History

```bash
cat ~/.bash_history
```

## Vim History

```bash
cat ~/.viminfo
```

## Command Execution via Logs

```bash
sudo grep -i "COMMAND" /var/log/auth.log*
```

---

# 9️⃣ Logs for Investigation

## System Logs

```bash
sudo cat /var/log/syslog
```

## Auth Logs

```bash
sudo cat /var/log/auth.log
```

## Third-Party Logs

```bash
ls /var/log/
```

---

# 🔟 /proc Filesystem (Live Forensics)

## Overview

```bash
ls /proc/
```

## Process Environment Variables

```bash
cat /proc/<PID>/environ | tr '\0' '\n'
```

## Current Process

```bash
ls -al /proc/self
```

---

# 1️⃣1️⃣ Network Configuration

## Interfaces

```bash
ip address show
```

## DNS

```bash
cat /etc/resolv.conf
cat /etc/hosts
```

---

# 1️⃣2️⃣ Quick Threat Hunting Checklist

* 🔍 Unknown processes running as root
* 🔍 Suspicious cron jobs or startup scripts
* 🔍 High network activity on uncommon ports
* 🔍 Deleted binaries still running (`lsof +L1`)
* 🔍 Modified `.bashrc`, `.profile`, cron files
* 🔍 Repeated auth failures or odd login times

---

# 1️⃣3️⃣ Advanced Blue Team & DFIR (What Was Missing)

## File Integrity & Timeline Analysis

```bash
stat <file>
find / -mtime -1 2>/dev/null
find /etc -ctime -1
```

### SUID / Privilege Escalation Binaries

```bash
find / -perm -4000 2>/dev/null
```

---

## Kernel & Rootkit Detection

```bash
lsmod
modinfo <module>
dmesg | tail
```

---

## systemd Persistence (Modern Attacks)

```bash
systemctl list-unit-files --type=service
systemctl list-units --type=service --state=running
ls /etc/systemd/system/
ls /usr/lib/systemd/system/
```

---

## Firewall, Routing & Network Manipulation

```bash
ip route
ip neigh
iptables -L -n -v
nft list ruleset
```

---

## Binary Trust & Malware Indicators

```bash
which ssh
ls -l $(which ssh)
file /bin/ls
ldd /bin/ls
strings <binary> | less
```

---

## Hidden Users & Account Abuse

```bash
awk -F: '$3 == 0 {print}' /etc/passwd
```

---

## Log Integrity & Tampering Detection

```bash
ls -lh /var/log/
journalctl --since yesterday
journalctl -u ssh
```

---

## Memory & Fileless Malware Inspection

```bash
cat /proc/<PID>/maps
ls -l /proc/<PID>/fd/
```

---

# 1️⃣4️⃣ Quick Incident Response Flow (Linux)

1️⃣ Identify suspicious process (`ps`, `top`, `pstree`)
2️⃣ Inspect network connections (`ss`, `lsof`)
3️⃣ Check persistence (cron, systemd, bashrc)
4️⃣ Review auth & system logs
5️⃣ Validate binaries & kernel modules
6️⃣ Look for fileless / deleted artifacts

---

# 📚 Learning References

* TryHackMe – Linux Forensics Room
* MITRE ATT&CK (Linux Techniques)
* Elastic Linux IR Playbooks

---

## ✅ GitHub Tips

* Use this as `LINUX-BLUE-TEAM-CHEATSHEET.md`
* Add command output examples later
* Link detections to MITRE ATT&CK IDs
* Extend with **YARA**, **Auditd**, **Sysmon for Linux**, **EDR notes**

---

🧠 *Built for SOC analysts, DFIR engineers, and defenders who think like attackers.*
