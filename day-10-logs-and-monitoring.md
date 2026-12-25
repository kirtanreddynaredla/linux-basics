# Day 10 - Logs and Monitoring

**Time:** 60 minutes

## Goal
Find and read system logs, track logins, and detect a brute-force attack, using the tools you learned in Days 3-4.

🔐 **Why this matters for security:** Logs are the "security camera footage" of a computer. After an incident, logs tell you **who**, **what**, **when** and **from where**. Good defenders also watch logs continuously to detect attacks as they happen (this is the core idea of a SIEM).

---

## 1. Where logs live

```bash
ls -lh /var/log
```
Expected output (shortened):
```
-rw-r----- 1 syslog adm   120K Dec 25 12:55 auth.log
drwxr-xr-x 2 root   root  4.0K Dec 25 09:54 apt
-rw-rw-r-- 1 root   utmp  290K Dec 25 09:54 btmp
-rw-r----- 1 syslog adm    95K Dec 25 12:55 syslog
-rw-rw-r-- 1 root   utmp   30K Dec 25 09:55 wtmp
...
```

| File | What it records |
|---|---|
| `/var/log/auth.log` | logins, `sudo`, SSH, user changes (**most important for security**) |
| `/var/log/syslog` | general system messages |
| `/var/log/kern.log` | kernel messages |
| `/var/log/apt/history.log` | software installed/removed |
| `/var/log/wtmp` | successful logins (read with `last`) |
| `/var/log/btmp` | **failed** logins (read with `sudo lastb`) |

🧩 **RHEL/Fedora:** `auth.log` → `/var/log/secure`; `syslog` → `/var/log/messages`. On **Fedora**, these files may not exist at all (journal only). Use `journalctl` below; it works everywhere.

> 🪟 **WSL / minimal installs:** `auth.log` may not exist. The journal commands in section 3 still work, and the practice file `sample_auth.log` from Day 3 lets you do the analysis anyway.

Most log files need `sudo` to read:
```bash
sudo tail -n 5 /var/log/auth.log
```
```
Dec 25 12:50:01 ubuntu-lab sudo: student : TTY=pts/0 ; PWD=/home/student ; USER=root ; COMMAND=/usr/bin/tail -n 5 /var/log/auth.log
Dec 25 12:50:01 ubuntu-lab sudo: pam_unix(sudo:session): session opened for user root(uid=0) by student(uid=1000)
Dec 25 12:50:01 ubuntu-lab sudo: pam_unix(sudo:session): session closed for user root
```
Notice: **your own `sudo` command was logged**. Everything privileged leaves a trace.

## 2. Watching logs live - `tail -f`

```bash
sudo tail -f /var/log/auth.log
```
Leave it running; in a **second terminal** run `sudo whoami`, or try `su - nonexistentuser`. New lines appear instantly. Press **Ctrl + C** to stop.

## 3. The systemd journal - `journalctl`

Works on every modern distro (Ubuntu, Fedora, RHEL).

```bash
journalctl -n 10 --no-pager
```
```
Dec 25 12:55:01 ubuntu-lab CRON[4011]: pam_unix(cron:session): session opened for user root(uid=0)
...
```

| Command | Meaning |
|---|---|
| `journalctl -n 20` | last 20 entries |
| `journalctl -f` | follow live |
| `journalctl -p err` | only errors and worse |
| `journalctl -u ssh` | one service (`sshd` on RHEL/Fedora) |
| `journalctl --since "1 hour ago"` | recent entries |
| `journalctl --since today` | today only |
| `journalctl -b` | since this boot |
| `journalctl _COMM=sudo` | everything run by `sudo` |
| `journalctl -t sshd` | by tag (SSH messages) |
| `journalctl -k` | kernel messages |

Try:
```bash
journalctl -p err --since today --no-pager | tail -n 5
journalctl _COMM=sudo -n 5 --no-pager
```
Reading a sudo entry (example):
```
Dec 25 12:50:01 ubuntu-lab sudo[4100]: student : TTY=pts/0 ; PWD=/home/student ; USER=root ; COMMAND=/usr/bin/whoami
```
= *student* ran `whoami` as *root* from folder `/home/student`.

## 4. Make your own log message - `logger`

```bash
logger -t mylab "Hello from my first Linux log entry"
journalctl -t mylab --no-pager
```
```
Dec 25 13:00:05 ubuntu-lab mylab[4200]: Hello from my first Linux log entry
```

## 5. Login history

```bash
last -n 5
```
```
student  pts/0   10.0.2.2    Fri Dec 25 12:30   still logged in
student  tty2    tty2        Fri Dec 25 09:55   still logged in
reboot   system boot  6.8.0-45-generic Fri Dec 25 09:54   still running
```
Failed logins (needs sudo):
```bash
sudo lastb -n 5
```
```
admin    ssh:notty    203.0.113.5      Fri Dec 25 11:02 - 11:02  (00:00)
root     ssh:notty    203.0.113.5      Fri Dec 25 11:02 - 11:02  (00:00)
btmp begins Mon Dec  1 00:00:01 2026
```
(On a machine not exposed to the internet, it may be empty: `btmp begins ...` only.)

Other quick checks:
```bash
who -b            # last boot time
last reboot | head -n 3
lastlog | head    # last login time of every account
```

## 6. 🌟 Detecting a brute-force attack (hands-on)

We use the practice file from Day 3. If you don't have it, re-create it by pasting the block from [Day 3](day-03-pipes-redirection-and-text-processing.md) (section 1).

```bash
cd ~/lab
```

### Step 1: How many failed vs successful logins?
```bash
echo "Failed:   $(grep -c 'Failed password' sample_auth.log)"
echo "Accepted: $(grep -c 'Accepted password' sample_auth.log)"
```
```
Failed:   9
Accepted: 2
```

### Step 2: Who is attacking, and how often?
```bash
grep "Failed password" sample_auth.log | awk '{print $11}' | sort | uniq -c | sort -nr
```
```
      5 203.0.113.5
      2 198.51.100.23
      2 192.0.2.77
```

### Step 3: Which accounts are being targeted?
```bash
grep "Failed password" sample_auth.log | awk '{print $9}' | sort | uniq -c | sort -nr
```
```
      6 root
      2 admin
      1 test
```
Attackers guess common usernames (`root`, `admin`, `test`).

### Step 4: Flag any IP with 3 or more failures
```bash
awk '/Failed password/ {count[$11]++} END {for (ip in count) if (count[ip] >= 3) print ip, count[ip]}' sample_auth.log
```
```
203.0.113.5 5
```
**Explanation:** `awk` keeps a counter per IP address (`count[$11]++`); at the `END` it prints every IP with 3+ failures. This is the same logic tools like **fail2ban** use to block attackers automatically.

### Step 5: Build a timeline of one suspect
```bash
grep "203.0.113.5" sample_auth.log | cut -d' ' -f1-3
```
```
Dec 25 10:01:12
Dec 25 10:01:15
Dec 25 10:01:18
Dec 25 10:07:31
Dec 25 10:10:00
```
Three attempts in six seconds (10:01:12 → 10:01:18) is far too fast for a human. It was an automated tool.

### Step 6: Did the attacker get in?
```bash
grep "Accepted" sample_auth.log | grep "203.0.113.5" || echo "No successful login from 203.0.113.5"
```
```
No successful login from 203.0.113.5
```
Good: the attack failed. In a real incident, "did they succeed?" is the very first question.

### Step 7: Review privileged actions
```bash
grep "sudo" sample_auth.log
```
```
Dec 25 10:06:10 server sudo: student : TTY=pts/0 ; PWD=/home/student ; USER=root ; COMMAND=/usr/bin/apt update
```

### Step 8: Write the incident note
```bash
cat > incident_report.txt << 'EOF'
INCIDENT NOTE
Date: 2026-12-25
Summary: Brute-force SSH attempts against root/admin/test.
Top source IP: 203.0.113.5 (5 failed attempts in under 10 minutes)
Result: No successful login from attacker IPs.
Action: Block 203.0.113.5; disable root SSH login; use key-based authentication.
EOF
cat incident_report.txt
```

## 7. Log rotation (why old logs disappear)

Logs are rotated (renamed, compressed, deleted) so they don't fill the disk:
```bash
ls /var/log/auth.log* 2>/dev/null
ls /etc/logrotate.d | head
```
```
/var/log/auth.log  /var/log/auth.log.1  /var/log/auth.log.2.gz
```
Read compressed logs without unzipping:
```bash
zcat /var/log/auth.log.2.gz | tail -n 3
```
🔐 Attackers often **delete or edit logs** to hide. Defenders send copies to a remote **log server** so they can't be wiped.

---

## Cheat box for today

| Command | Meaning |
|---|---|
| `sudo tail -f /var/log/auth.log` | live security log |
| `journalctl -u SERVICE` / `-p err` / `--since "1 hour ago"` | query the journal |
| `last` / `sudo lastb` / `lastlog` | successful / failed / last logins |
| `logger -t TAG "msg"` | write a log message |
| `grep "Failed" LOG \| awk '{print $11}' \| sort \| uniq -c \| sort -nr` | top attacking IPs |
| `zcat file.gz` | read compressed log |

---

## ✅ Practice Challenge
Using `sample_auth.log`:
1. How many **distinct** IP addresses had a failed login?
2. Show every line from IP `192.0.2.77`.
3. List only the **times** (HH:MM:SS) of all `Accepted` logins.
4. Print every IP with **exactly 2** failures.

<details><summary>Answers</summary>

```bash
grep "Failed" sample_auth.log | awk '{print $11}' | sort -u | wc -l                 # 3
grep "192.0.2.77" sample_auth.log
grep "Accepted" sample_auth.log | awk '{print $3}'                                  # 10:05:44  10:09:15
awk '/Failed password/ {c[$11]++} END {for (ip in c) if (c[ip]==2) print ip}' sample_auth.log
# 198.51.100.23
# 192.0.2.77
```
</details>

## ❓ Quick Quiz
1. Which log file records `sudo` usage on Ubuntu?
2. What does `tail -f` do?
3. Why would an attacker try to delete logs?
4. What is a sign that a login attempt came from a script, not a human?

<details><summary>Answers</summary>

1. `/var/log/auth.log` (and the journal).
2. Shows new lines as they are added to a file (live follow).
3. To hide evidence of what they did.
4. Many attempts within seconds, rotating through common usernames.
</details>

⬅️ [Day 9](day-09-network-scanning-and-netcat.md) | ➡️ [Day 11 - Packages and Patching](day-11-packages-and-patching.md)
